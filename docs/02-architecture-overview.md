# 2. Architecture Overview

This page is the **mental model**. Read it once, then keep it as a reference. Almost every other doc assumes you understand the layers and the boot sequence described here.

---

## Why this architecture

Classic WordPress themes look like this:

```php
// functions.php — typical "starter theme"
function my_theme_setup() {
    add_theme_support( 'title-tag' );
    add_theme_support( 'post-thumbnails' );
}
add_action( 'after_setup_theme', 'my_theme_setup' );

function my_theme_enqueue_assets() {
    wp_enqueue_style( 'main', get_stylesheet_uri() );
}
add_action( 'wp_enqueue_scripts', 'my_theme_enqueue_assets' );

require_once get_template_directory() . '/inc/cpts.php';
require_once get_template_directory() . '/inc/blocks.php';
require_once get_template_directory() . '/inc/admin.php';
// …a hundred more requires…
```

That works for tiny themes. It falls over as the theme grows:

- Functions are global → name collisions, hard to mock.
- Hooks are registered inline → no way to see the surface area at a glance.
- No dependency graph → can't reason about ordering.
- Tests are integration-only → slow and brittle.

The Elementary framework replaces that with **four layers** and a single **boot sequence**.

---

## The four layers

```text
┌───────────────────────────────────────────────────────────────────┐
│  Layer 4: WordPress integration boundary (functions.php)          │
│  ── defines constants, requires autoload, calls Main::get_instance│
└─────────────────────────┬─────────────────────────────────────────┘
                          ▼
┌───────────────────────────────────────────────────────────────────┐
│  Layer 3: Application (inc/)                                      │
│  ── ThemeKernel, Main, Providers/, Core/, Modules/                │
│  ── Theme-specific. Knows about your business rules.              │
└─────────────────────────┬─────────────────────────────────────────┘
                          ▼
┌───────────────────────────────────────────────────────────────────┐
│  Layer 2: Framework (inc/Framework/)                              │
│  ── Container, Kernel, ModuleLoader, ServiceProvider, Abstracts   │
│  ── Theme-agnostic. Could be lifted into another project.         │
└─────────────────────────┬─────────────────────────────────────────┘
                          ▼
┌───────────────────────────────────────────────────────────────────┐
│  Layer 1: Vendor (vendor/)                                        │
│  ── PHP-DI, Spatie discoverer, PSR-11, Brain Monkey, PHPUnit      │
│  ── External, versioned.                                          │
└───────────────────────────────────────────────────────────────────┘
```

Dependencies flow **downward only**. Layer 3 imports from Layer 2. Layer 2 imports from Layer 1. Layer 2 must not import from Layer 3 — if it ever needs to, that's a sign the abstraction belongs in Layer 2 instead.

---

## The boot sequence

This is the single most important diagram in these docs. Every component you'll write either runs **inside** one of the boxes below, or hooks itself in at one of the marked points.

```text
WordPress loads functions.php
        │
        ├──── constants defined (ELEMENTARY_THEME_VERSION, ..._BUILD_DIR, etc.)
        │
        ├──── require inc/Autoloader.php; Autoloader::autoload()
        │       └─── Composer's vendor/autoload.php is required
        │
        └──── Main::get_instance()
                │
                └─── new ThemeKernel()
                        │
                        ├─── parent::__construct() (Framework\Kernel)
                        │       ├─── Container::build()      ← creates PHP-DI container
                        │       │       useAutowiring(true)
                        │       │       useAttributes(true)
                        │       │
                        │       └─── container self-binds:
                        │             ┌──────────────────────────────┐
                        │             │ Kernel::class    → $this     │
                        │             │ ThemeKernel::class → $this   │
                        │             │ Container::class → container │
                        │             └──────────────────────────────┘
                        │
                        ├─── $this->module_paths = [ inc/Modules/ ]
                        │
                        └─── $this->boot()
                                │
                                ├─── Phase 1: register_providers()
                                │       for each $providers class:
                                │         $provider = $container->make($class)
                                │         $provider->register($container)
                                │       (all bindings are now in place)
                                │
                                ├─── Phase 2: boot_providers()
                                │       for each booted provider:
                                │         $provider->boot($container)
                                │       (providers can resolve cross-provider deps)
                                │
                                └─── Phase 3: register_modules()
                                        ModuleLoader::load(path)
                                          ├─── Spatie::Discover finds classes
                                          ├─── filter: instantiable
                                          ├─── filter: implements ModuleInterface
                                          ├─── container->make() each one
                                          ├─── usort by load_order() ascending
                                          ├─── for each module in order:
                                          │      if can_register():
                                          │         module->register_hooks()
                                          │         do_action('elementary_theme_module_registered', $module)
                                          └─── do_action('elementary_theme_kernel_booted', $kernel)
        │
        ▼
WordPress proceeds with the rest of its lifecycle.
Every hook the modules and providers added is now live.
init / wp_enqueue_scripts / render_block_* / rest_api_init / etc. all fire normally.
```

### Why the two-phase provider lifecycle

Providers split into `register()` and `boot()` so that **all bindings are guaranteed to be present before any provider tries to resolve a cross-provider dependency**.

Concrete example: imagine you have two providers.

- `LoggingServiceProvider::register()` binds a `Logger`.
- `AnalyticsServiceProvider::boot()` wants to resolve `Logger` and pass it to an analytics tracker.

If both phases were collapsed into one method, the order of `$providers` would matter — if `AnalyticsServiceProvider` ran first, the `Logger` wouldn't be bound yet and resolution would explode.

With the two-phase lifecycle:

1. Phase 1 runs `register()` on **every** provider — both Logger and Analytics now have their bindings in place.
2. Phase 2 runs `boot()` on every provider — Analytics can freely resolve Logger regardless of declaration order.

This is the same pattern Laravel uses and for the same reason.

---

## Hybrid discovery model

Modules and providers are both how you "add code to the framework", but they're for different shapes of work.

| Use a **Service Provider** when… | Use an **auto-discovered Module** when… |
|---|---|
| The service needs scalar config (paths, version, secrets) | The class is mostly defined by overriding a few template methods on an abstract |
| There are several related services to wire up together | Each instance is independent and stateless |
| You want explicit, IDE-clickable visibility into what gets registered | You expect to add many similar classes over time (one per CPT, one per block, etc.) |
| The service binds in a non-default scope (transient, etc.) | The default — single instance per request — is fine |

The current theme uses both:

- `CoreServiceProvider` binds `Assets` (needs `ELEMENTARY_THEME_BUILD_DIR` + `ELEMENTARY_THEME_BUILD_URI`) and `ThemeSupport`.
- The block extensions (`MediaTextButton`, `MediaTextColumns`, `MediaTextVideo`) live in `inc/Modules/BlockExtensions/` and are auto-discovered.

If you're not sure which one to use, default to **module + abstract**. It's lower-ceremony and easier to test.

---

## The four contracts

The framework's surface area for "your code runs at the right moment" is small on purpose. Four interfaces, used at different scopes.

```text
┌──────────────────────────────────────────────────────────────────┐
│ Registrable                                                       │
│   ┌────────────────────────────────────────────────────────┐     │
│   │ public function register_hooks(): void                 │     │
│   └────────────────────────────────────────────────────────┘     │
│   Anything that adds WP actions/filters. The framework calls    │
│   this exactly once after construction.                          │
└──────────────────────────────────────────────────────────────────┘
                          ▲ extends
                          │
┌──────────────────────────────────────────────────────────────────┐
│ ModuleInterface                                                  │
│   ┌────────────────────────────────────────────────────────┐     │
│   │ public function can_register(): bool                   │     │
│   │ public function load_order(): int                      │     │
│   └────────────────────────────────────────────────────────┘     │
│   Auto-discoverable feature module. Gets sorted by load_order   │
│   and gated by can_register before register_hooks() fires.       │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│ ServiceProviderInterface                                         │
│   ┌────────────────────────────────────────────────────────┐     │
│   │ public function register(Container $c): void           │     │
│   │ public function boot(ContainerInterface $c): void      │     │
│   └────────────────────────────────────────────────────────┘     │
│   The explicit binding layer. Listed by class name in           │
│   Kernel::$providers.                                            │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│ Bootable                                                         │
│   ┌────────────────────────────────────────────────────────┐     │
│   │ public function boot(): void                           │     │
│   └────────────────────────────────────────────────────────┘     │
│   Optional. Marker for non-WP startup work. Most code does NOT  │
│   need this — use Registrable for hook wiring.                   │
└──────────────────────────────────────────────────────────────────┘
```

Decision table:

| You're writing… | Implement / extend |
|-----------------|--------------------|
| A custom post type | `extends AbstractPostType` (already implements `ModuleInterface`) |
| A taxonomy | `extends AbstractTaxonomy` |
| A block extension | `extends AbstractBlockExtension` |
| A REST controller | `extends AbstractRestController` |
| A shortcode | `extends AbstractShortcode` |
| A theme-wide service with config (paths, version) | `implements Registrable`, register in a `ServiceProvider` |
| A module that doesn't fit an existing abstract | `implements ModuleInterface` directly |
| A non-WP startup task (rare) | `implements Bootable` |

---

## Why a real DI container

The legacy theme used `Singleton::get_instance()` everywhere. Three problems with that approach:

1. **Hidden dependencies.** A class calling `OtherThing::get_instance()` inside its constructor never declares the dependency anywhere readable.
2. **Untestable.** You cannot swap the singleton for a mock. `get_instance()` always returns the same global object.
3. **Eagerly instantiated.** Singletons usually self-register in their constructor, so importing the class file means running its hook registration. That makes ordering implicit and hard to reason about.

A DI container solves all three:

1. Dependencies are listed in `__construct()`. PHPStan, your IDE, and your eyeballs all see them.
2. The container can be told `set(Foo::class, $mock)` in tests, and every class that asks for `Foo` gets the mock.
3. Instantiation is lazy. Nothing is built until someone asks for it.

We use [PHP-DI](https://php-di.org/) under the hood for autowiring, but our code only sees the `Container` facade. If we ever swap PHP-DI for another PSR-11 container, only one file changes.

---

## What runs at request time

Putting it all together, here's the actual call sequence on a typical front-end request:

1. WordPress loads `wp-load.php` and eventually requires the active theme's `functions.php`.
2. `functions.php` defines constants, requires Composer autoload, and calls `Main::get_instance()`.
3. `Main::__construct()` builds a `ThemeKernel`, which builds a `Container` and runs the three-phase boot.
4. By the time `functions.php` returns, every hook the theme cares about is registered.
5. WordPress fires `init`, then template loading, then `wp_enqueue_scripts`, then `render_block_*` filters as the page renders. Each registered module receives its hook calls in WordPress's normal order.

There are no hidden lifecycle steps. If a module needs to do something, it does it inside a hook callback. Nothing runs unless a hook fires.

---

## Where to read next

- The container in detail → [Dependency Injection](03-dependency-injection.md)
- Writing a provider → [Service Providers](04-service-providers.md)
- The auto-discovery machinery → [Modules & Auto-Discovery](05-modules-and-discovery.md)
- Testing the things you just wrote → [Testing](08-testing.md)
