# 7. Traits Catalogue

Traits are PHP's mechanism for **horizontal code reuse** — slotting a chunk of methods and properties into a class without inheritance. The framework ships four traits, each solving a specific, narrow problem.

| Trait | Status | Use when |
|-------|--------|----------|
| [`AssetLoaderTrait`](#assetloadertrait) | Recommended | A service registers webpack-built scripts/styles. |
| [`ContainerAwareTrait`](#containerawaretrait) | Recommended (advanced) | The class genuinely needs the container itself (rare). |
| [`AutoloaderTrait`](#autoloadertrait) | Internal | Composer autoload bootstrap with an admin notice fallback. |
| [`Singleton`](#singleton-legacy) | **Legacy** | Only `Main`. Do not use in new code. |

All live in [`inc/Framework/Traits/`](../inc/Framework/Traits/).

---

## `AssetLoaderTrait`

Source: [`inc/Framework/Traits/AssetLoaderTrait.php`](../inc/Framework/Traits/AssetLoaderTrait.php)

### What it does

Wraps `wp_register_script` and `wp_register_style` so they read dependency + version info from webpack's auto-generated `.asset.php` manifest files. Falls back to `filemtime()` for the version when no manifest exists.

### Required properties

The consumer class **must** populate two properties before calling the trait's methods. Pass them via constructor:

```php
protected string $build_dir = '';   // absolute filesystem path (no trailing slash)
protected string $build_uri = '';   // public URL of the same directory
```

### Methods (all `protected`)

```php
protected function register_script(
    string $handle,
    string $file,
    array $deps = [],
    string|bool|null $ver = false,
    bool $in_footer = true,
): bool;

protected function register_style(
    string $handle,
    string $file,
    array $deps = [],
    string|bool|null $ver = false,
    string $media = 'all',
): bool;

protected function get_asset_meta(
    string $file,
    array $deps = [],
    string|bool|null $ver = false,
): array;

protected function get_file_version(
    string $file,
    string|bool|null $ver = false,
): int|string|bool;
```

Both `register_*` methods:

1. Return `false` if `$build_dir/$file` doesn't exist (silently skip — useful when assets haven't been built yet).
2. Look for `$build_dir/$file_without_ext.asset.php`. If present, that file is `require`d and its `dependencies` + `version` are used.
3. Fall back to `filemtime()` as version if no manifest.
4. Forward the merged result to `wp_register_script` / `wp_register_style`.

### Canonical use

```php
namespace rtCamp\Theme\Elementary\Core;

use rtCamp\Theme\Elementary\Framework\Contracts\Registrable;
use rtCamp\Theme\Elementary\Framework\Traits\AssetLoaderTrait;

class Assets implements Registrable {

    use AssetLoaderTrait;

    public function __construct( string $build_dir, string $build_uri ) {
        $this->build_dir = $build_dir;
        $this->build_uri = $build_uri;
    }

    public function register_hooks(): void {
        add_action( 'wp_enqueue_scripts', [ $this, 'register_assets' ] );
        add_action( 'wp_enqueue_scripts', [ $this, 'enqueue_assets' ] );
    }

    public function register_assets(): void {
        $this->register_script( 'core-navigation', 'js/frontend/core-navigation.js' );
        $this->register_style( 'main-style', 'css/frontend/styles.css' );
    }

    public function enqueue_assets(): void {
        wp_enqueue_style( 'main-style' );
    }
}
```

### Tips

- The `$file` parameter is relative to `$build_dir`. Use forward slashes regardless of OS.
- The methods don't enqueue — they only **register**. Call `wp_enqueue_script()` / `wp_enqueue_style()` separately when you want the asset to actually load. This split is useful for assets that should be enqueued only when a specific block renders.
- If you have multiple build outputs (admin + frontend), inject `$build_dir` and `$build_uri` differently per service. The trait doesn't care about the directory structure.

---

## `ContainerAwareTrait`

Source: [`inc/Framework/Traits/ContainerAwareTrait.php`](../inc/Framework/Traits/ContainerAwareTrait.php)

### What it does

Provides a drop-in implementation of `Framework\Contracts\ContainerAware`. The class gets a `$container` property and `set_container()` / `get_container()` methods.

### Methods

```php
public function set_container( ContainerInterface $container ): void;
public function get_container(): ContainerInterface;  // throws ContainerException if not set
```

### When to use it

**Rarely.** Reach for this only when the class genuinely doesn't know its dependencies in advance. Examples:

- A dispatcher that resolves handlers by string name (e.g. `EventDispatcher` resolving handler classes from an event type string).
- A factory that builds a different sub-service depending on runtime config.
- A CLI host registering commands looked up by name.

For every other case, **inject the specific dependencies you need** via the constructor.

### Anti-example

```php
// ❌ Don't do this.
class WelcomeEmail implements Registrable {
    use ContainerAwareTrait;

    public function register_hooks(): void {
        add_action( 'user_register', [ $this, 'send' ] );
    }

    public function send( int $user_id ): void {
        // Service-locator style: reach into container at every call site.
        $mailer = $this->get_container()->get( Mailer::class );
        $mailer->send( /* ... */ );
    }
}
```

Versus:

```php
// ✅ Do this.
class WelcomeEmail implements Registrable {

    public function __construct( private Mailer $mailer ) {}

    public function register_hooks(): void {
        add_action( 'user_register', [ $this, 'send' ] );
    }

    public function send( int $user_id ): void {
        $this->mailer->send( /* ... */ );
    }
}
```

If the class needs `Mailer`, declare it in the constructor. The dependency is visible, the test setup is trivial, and there's no hidden coupling to the container.

---

## `AutoloaderTrait`

Source: [`inc/Framework/Traits/AutoloaderTrait.php`](../inc/Framework/Traits/AutoloaderTrait.php)

### What it does

Tries to require Composer's `vendor/autoload.php`. If the file is missing, queues an admin notice and returns `false`. Used by `inc/Autoloader.php` to fail gracefully when `composer install` hasn't been run.

### When to use it

You probably won't. It's used once, in `inc/Autoloader.php`, to bootstrap the autoloader. If you're writing a separate plugin or sub-loader that needs the same fail-gracefully behaviour, this is the pattern to follow.

---

## `Singleton` (legacy)

Source: [`inc/Framework/Traits/Singleton.php`](../inc/Framework/Traits/Singleton.php)

### What it does

Implements the classic singleton pattern with late static binding, so subclasses get their own instance. Adds a `do_action('elementary_theme_singleton_init_{class}', ...)` hook on first construction.

### Why it's labelled legacy

Singletons were the previous theme's primary mechanism for everything. Post-refactor, the DI container handles **all** lifecycle management. Singletons are problematic because:

- They hide dependencies (callers reach in via `get_instance()`).
- They cannot be replaced with mocks in tests.
- They tend to eagerly instantiate their dependents in `__construct()`, making ordering implicit.

### The single sanctioned use

`Main` uses `Singleton` because `functions.php` needs a stable global handle to reach the kernel — `Main::get_instance()`. That's it. Every other piece of code resolves through the container.

### Decision rule for new code

**Don't add `use Singleton`.** If you find yourself wanting a singleton, the answer is one of:

| Need | Use this instead |
|------|------------------|
| "I want one instance shared across the request." | Default container scope already does this. Just `get()` the class. |
| "I want global access to this service." | Inject it via constructor. If a particular hook callback needs it, register the callback as a method on the service itself. |
| "Other code needs to fire hooks when this initialises." | Use the existing `elementary_theme_module_registered` / `elementary_theme_kernel_booted` hooks, or fire your own from inside the service. |
| "I'm porting legacy code that calls `X::get_instance()` everywhere." | See [Migration Guide](12-migration-guide.md). |

---

## Trait conventions

- Traits **must not** define properties or methods that shadow names in the consuming class. The compiler will reject the use.
- Traits **may** declare `abstract` methods — useful for "this trait expects the class to provide X". `AssetLoaderTrait` does this implicitly through its property contract.
- Traits cannot implement interfaces. If the trait should make a class satisfy a contract, document that the consuming class must `implements TheInterface` itself. `ContainerAwareTrait` is paired with `ContainerAware`; you write both.
- Don't reach for `use` on more than 2–3 traits per class. If you're combining many traits, you probably want composition (inject a helper object) instead.

---

## See also

- The contracts that pair with `ContainerAwareTrait` → [Architecture Overview § Four contracts](02-architecture-overview.md#the-four-contracts)
- Migrating away from `Singleton` → [Migration Guide](12-migration-guide.md)
- The class `AssetLoaderTrait` is most often used in → [Recipes § Adding an enqueued asset](09-recipes.md#enqueue-a-new-script-or-style)
