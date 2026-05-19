# 5. Modules & Auto-Discovery

Modules are the **low-ceremony way to add a feature**. You write one class that implements `ModuleInterface` (usually by extending an abstract), drop it under `inc/Modules/`, and the framework finds it, instantiates it, and calls `register_hooks()` for you.

There is no registry. There is no central list to maintain. The system scales linearly with the number of features without paying ongoing per-feature wiring cost.

---

## What a module is

A module is any class that:

1. Implements `Framework\Contracts\ModuleInterface`.
2. Lives under a directory listed in `Kernel::$module_paths`.
3. Is concrete (not abstract, not an interface, not a trait).

The `ModuleInterface` contract has three methods:

```php
interface ModuleInterface extends Registrable {

    /** Whether the module should be registered on this request. */
    public function can_register(): bool;

    /** Lower number runs first. Defaults to 10 in the abstracts. */
    public function load_order(): int;

    /** Inherited from Registrable. Wire WP hooks here. */
    public function register_hooks(): void;
}
```

Most of the time you won't implement this interface directly — you'll extend one of the abstracts in [`inc/Framework/Abstracts/`](../inc/Framework/Abstracts/), each of which already implements `ModuleInterface` with sensible defaults.

---

## What the loader does

Source: [`inc/Framework/Module/ModuleLoader.php`](../inc/Framework/Module/ModuleLoader.php)

Pseudocode for `ModuleLoader::load($directory)`:

```text
1. Assert $directory exists. Throw ModuleException if not.

2. Use Spatie\StructureDiscoverer\Discover::in($directory)->classes()->get()
   to recursively find every PHP class declared under $directory.

3. For each discovered class:
   - Reflect on it.
   - Skip if not instantiable (abstract, interface, trait).
   - Skip if it does not implement ModuleInterface.

4. Resolve each surviving class via $container->make(Class::class).
   make() always returns a fresh instance — modules are not shared.

5. Stable-sort the array by ModuleInterface::load_order() ascending.

6. For each module in order:
   - If can_register() returns false, skip.
   - Otherwise, call register_hooks().
   - Store the instance keyed by class name.
   - Fire do_action('elementary_theme_module_registered', $module).

7. Return; the kernel marks itself booted.
```

`Spatie\StructureDiscoverer\Discover` is a small library that walks the filesystem and gives you back FQCNs. It's the same primitive 10up's framework uses.

The container `make()` call is what makes module construction injectable — if your module declares dependencies, PHP-DI wires them up automatically.

---

## `load_order`

A simple integer priority used to sort modules before they register their hooks.

| Range | Conventional use |
|-------|------------------|
| 1 – 4 | Reserved for framework internals (rare) |
| 5     | Early infrastructure (e.g. disabling core features) |
| 9     | Taxonomies — must register before their post types |
| 10    | Default — post types, block extensions, generic features |
| 15 – 20 | Anything that depends on a default-ordered module |
| 100+  | Late hooks (logging, metrics, deferred work) |

`AbstractTaxonomy` overrides the default to `9` so taxonomies are always registered before post types that reference them. All other abstracts default to `10`.

Override `load_order()` in your module if you need a specific position:

```php
class DisableEmojis implements ModuleInterface {
    public function can_register(): bool { return true; }
    public function load_order(): int    { return 5; }    // ← run early
    public function register_hooks(): void {
        remove_action( 'wp_head', 'print_emoji_detection_script', 7 );
        remove_action( 'wp_print_styles', 'print_emoji_styles' );
    }
}
```

---

## `can_register`

The gate. If it returns `false`, the module is **discovered and instantiated** but `register_hooks()` is never called.

Use it for:

```php
// Admin-only feature.
public function can_register(): bool {
    return is_admin();
}

// Frontend-only feature.
public function can_register(): bool {
    return ! is_admin();
}

// Feature flag.
public function can_register(): bool {
    return defined( 'ELEMENTARY_ENABLE_ANALYTICS' ) && ELEMENTARY_ENABLE_ANALYTICS;
}

// Capability-gated.
public function can_register(): bool {
    return current_user_can( 'manage_options' );
}
```

`can_register()` runs **after** the container has built the module, so it can use any dependencies the constructor took. It runs **before** WordPress's main hook fires, so it can read `is_admin()` and constants but cannot consult anything that requires `init` to have fired.

---

## `register_hooks`

The single method where the module wires itself into WordPress. By the time this runs, the container has resolved all dependencies and `can_register()` has returned `true`.

```php
public function register_hooks(): void {
    add_action( 'init', [ $this, 'register_post_type' ] );
    add_filter( 'the_content', [ $this, 'append_disclaimer' ] );
    add_filter( 'render_block_core/cover', [ $this, 'transform' ], 10, 2 );
}
```

The abstracts you'll usually extend already provide a `register_hooks()` implementation, so you typically don't write this method yourself.

---

## Where modules live

```text
inc/Modules/
├── BlockExtensions/
│   ├── MediaTextButton.php
│   ├── MediaTextColumns.php
│   └── MediaTextVideo.php
├── PostTypes/                       ← convention: one folder per concern
│   └── Article.php
├── Taxonomies/
│   └── Category.php
├── Shortcodes/
│   └── CurrentYear.php
└── Rest/
    └── HealthCheckController.php
```

The structure inside `inc/Modules/` is **for your benefit only** — the loader walks the entire tree recursively. Use folders to group related modules; don't over-engineer the layout.

If you have a feature that's bigger than a single class — e.g. a CPT + its taxonomy + its REST controller — you can group them under a single sub-folder, but each class is still discovered independently.

---

## Adding a new module path

Sometimes you want to load modules from a folder outside `inc/Modules/`. Override `module_paths` in `ThemeKernel`:

```php
class ThemeKernel extends Kernel {

    protected array $providers = [
        CoreServiceProvider::class,
    ];

    public function __construct( ?Container $container = null ) {
        parent::__construct( $container );

        $this->module_paths = [
            ELEMENTARY_THEME_TEMP_DIR . '/inc/Modules',
            ELEMENTARY_THEME_TEMP_DIR . '/inc/Experiments', // ← additional path
        ];
    }
}
```

Each path is loaded in order. Modules from different paths share the same global `load_order` sort, so the path order itself doesn't affect WP hook ordering.

---

## Dependencies in modules

Modules go through the container, so they can declare constructor dependencies.

```php
class WelcomeNotice extends AbstractAdminNotice {

    public function __construct(
        private NoticeRepository $repository,
        private CurrentUser $user,
    ) {}

    // ... etc.
}
```

PHP-DI autowires both parameters. If either dependency requires a factory binding, register it in a service provider — providers run before modules.

**Don't** call `Container::get()` inside a module. Always inject what you need.

---

## Disabling a module

Three ways, in order of preference:

1. **`can_register()` returns `false`.** Best for runtime/feature-flag gating.
2. **Delete the file.** Best for "this code shouldn't exist anymore".
3. **Move it out of a `$module_paths` directory.** Best when you want to keep the source around but stop loading it.

There is intentionally no "disable a module by name" registry. The framework's surface area is small on purpose.

---

## Worked example: a full feature

Goal: a custom post type called "Recipe", with its own "Cuisine" taxonomy, and a REST endpoint for fetching recipes by cuisine.

Three files, all auto-discovered:

```php
// inc/Modules/PostTypes/Recipe.php
namespace rtCamp\Theme\Elementary\Modules\PostTypes;

use rtCamp\Theme\Elementary\Framework\Abstracts\AbstractPostType;

class Recipe extends AbstractPostType {
    public function get_slug(): string           { return 'recipe'; }
    public function get_singular_label(): string { return 'Recipe'; }
    public function get_plural_label(): string   { return 'Recipes'; }

    public function get_menu_icon(): string {
        return 'dashicons-food';
    }

    protected function args(): array {
        return [
            'rewrite' => [ 'slug' => 'recipes' ],
            'taxonomies' => [ 'cuisine' ],
        ];
    }
}
```

```php
// inc/Modules/Taxonomies/Cuisine.php
namespace rtCamp\Theme\Elementary\Modules\Taxonomies;

use rtCamp\Theme\Elementary\Framework\Abstracts\AbstractTaxonomy;

class Cuisine extends AbstractTaxonomy {
    public function get_slug(): string           { return 'cuisine'; }
    public function get_singular_label(): string { return 'Cuisine'; }
    public function get_plural_label(): string   { return 'Cuisines'; }
    public function get_object_types(): array    { return [ 'recipe' ]; }
    // load_order is 9 by default, so this registers before the Recipe CPT.
}
```

```php
// inc/Modules/Rest/RecipeController.php
namespace rtCamp\Theme\Elementary\Modules\Rest;

use rtCamp\Theme\Elementary\Framework\Abstracts\AbstractRestController;
use WP_REST_Request;
use WP_REST_Response;
use WP_REST_Server;

class RecipeController extends AbstractRestController {

    public function get_namespace(): string { return 'elementary/v1'; }
    public function get_rest_base(): string { return 'recipes'; }

    public function register_routes(): void {
        register_rest_route(
            $this->namespace,
            '/' . $this->rest_base,
            [
                'methods'             => WP_REST_Server::READABLE,
                'callback'            => [ $this, 'index' ],
                'permission_callback' => '__return_true',
                'args'                => [
                    'cuisine' => [
                        'type'              => 'string',
                        'sanitize_callback' => 'sanitize_text_field',
                    ],
                ],
            ]
        );
    }

    public function index( WP_REST_Request $request ): WP_REST_Response {
        $cuisine = $request->get_param( 'cuisine' );

        $query = new \WP_Query( [
            'post_type' => 'recipe',
            'tax_query' => $cuisine ? [
                [ 'taxonomy' => 'cuisine', 'field' => 'slug', 'terms' => $cuisine ],
            ] : [],
        ] );

        return new WP_REST_Response( $query->posts );
    }
}
```

Three files. Zero edits anywhere else. Restart PHP and a `GET /wp-json/elementary/v1/recipes?cuisine=italian` works.

The taxonomy registers at `load_order = 9`, the CPT at `10`, and the REST controller at `10`. They register in that order. WordPress fires `init`, both `register_taxonomy` and `register_post_type` run; later, `rest_api_init` fires and the controller registers its routes. No manual ordering required.

---

## Common questions

**Does discovery slow down every request?**
A little. Spatie's discoverer is fast (single filesystem walk, reflection only on candidates), and the result is cacheable. If you ever measure a startup hit, enable PHP-DI's compiled container (see [Dependency Injection § Compiled container](03-dependency-injection.md#compiled-container-production)) and consider caching the discovery results.

**Can I see all loaded modules at runtime?**
Yes. `Main::get_instance()->get_kernel()->get_module_loader()->get_modules()` returns the array.

**Can I hook into module registration to wrap or replace one?**
The framework fires `do_action('elementary_theme_module_registered', $module)` after each module's `register_hooks()` runs. You can use that for observability. Replacing a module wholesale isn't supported by the loader — fork the file or use `can_register()` to disable the upstream one and add your replacement.

**What if I want a module that's not in `inc/Modules/`?**
Add its directory to `Kernel::$module_paths` (see above).

**Can a module be a singleton in the container?**
The loader uses `make()`, which ignores singleton bindings and always returns a fresh instance. If you want the module's instance to be shared, the loader stores it after registration; you can retrieve it via `$loader->get(Foo::class)`.

---

## See also

- The abstracts that make modules easy to write → [Abstracts Reference](06-abstracts.md)
- Copy-paste templates for each module type → [Recipes](09-recipes.md)
- Testing modules in isolation → [Testing](08-testing.md)
