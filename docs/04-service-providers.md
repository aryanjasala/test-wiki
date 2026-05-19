# 4. Service Providers

A service provider is **a class that groups related container bindings and the post-binding wiring that goes with them**. It's the explicit, IDE-visible half of the hybrid discovery model.

If [auto-discovered modules](05-modules-and-discovery.md) are "the framework finds your code", service providers are "you tell the framework what to wire".

---

## When to write a provider

Use a provider when **at least one** of these is true:

- The service constructor takes scalar config (path, version, URL, secret).
- Two or more services share construction logic (same factory dependencies).
- You want a named binding (`'theme.version'`, not `Version::class`).
- The boot needs to happen at a specific point relative to other providers (use the two-phase lifecycle).
- You want the registration to be discoverable by reading a single list in `ThemeKernel::$providers`.

Use a module instead when:

- The class is a CPT / taxonomy / block extension / shortcode / REST controller — anything that extends an abstract.
- The class has either zero constructor args or only autowireable typed dependencies.
- You expect to add many similar classes over time.

When in doubt, default to module + abstract. Providers carry more ceremony.

---

## The lifecycle

Providers run in two phases, in declaration order within each phase:

```text
Phase 1: register() — bind only, no resolution
  ProviderA::register($container)
  ProviderB::register($container)
  ProviderC::register($container)

Phase 2: boot() — bindings complete, safe to resolve
  ProviderA::boot($container)
  ProviderB::boot($container)
  ProviderC::boot($container)
```

The split exists so any provider's `boot()` can safely resolve a service bound by **any** provider, regardless of which one was declared first.

### What to do in `register()`

- Call `$container->set()` to bind services.
- Define factory closures.
- **Do not** call `$container->get()`. Bindings from other providers may not exist yet.
- **Do not** add WordPress hooks. Save that for `boot()`.

### What to do in `boot()`

- Resolve services via `$container->get()`.
- Call their `register_hooks()` methods so they wire themselves into WordPress.
- Perform cross-service setup that requires multiple resolved services.

---

## The abstract base class

Source: [`inc/Framework/Providers/ServiceProvider.php`](../inc/Framework/Providers/ServiceProvider.php)

```php
namespace rtCamp\Theme\Elementary\Framework\Providers;

abstract class ServiceProvider implements ServiceProviderInterface {

    public function register( Container $container ): void {
        // Default: no-op. Override to bind services.
    }

    public function boot( ContainerInterface $container ): void {
        // Default: no-op. Override to resolve + wire.
    }

    /**
     * @return array<int, string>
     */
    public function provides(): array {
        // Optional self-description. Not used by the framework today.
        return [];
    }
}
```

Both lifecycle methods are no-ops by default. You override only the phase you need.

---

## The canonical example

`CoreServiceProvider` registers the two services that need explicit configuration: `Assets` (needs build paths) and `ThemeSupport` (needs a feature list).

```php
namespace rtCamp\Theme\Elementary\Providers;

use Psr\Container\ContainerInterface;
use rtCamp\Theme\Elementary\Core\Assets;
use rtCamp\Theme\Elementary\Core\ThemeSupport;
use rtCamp\Theme\Elementary\Framework\Container\Container;
use rtCamp\Theme\Elementary\Framework\Providers\ServiceProvider;

class CoreServiceProvider extends ServiceProvider {

    public function register( Container $container ): void {
        $container->set(
            Assets::class,
            static fn (): Assets => new Assets(
                ELEMENTARY_THEME_BUILD_DIR,
                ELEMENTARY_THEME_BUILD_URI,
            )
        );

        $container->set(
            ThemeSupport::class,
            static fn (): ThemeSupport => new ThemeSupport()
        );
    }

    public function boot( ContainerInterface $container ): void {
        $container->get( Assets::class )->register_hooks();
        $container->get( ThemeSupport::class )->register_hooks();
    }

    /**
     * @return array<int, string>
     */
    public function provides(): array {
        return [
            Assets::class,
            ThemeSupport::class,
        ];
    }
}
```

That class is then listed in `ThemeKernel::$providers`:

```php
class ThemeKernel extends Kernel {

    protected array $providers = [
        CoreServiceProvider::class,
        // Add more providers here.
    ];
}
```

---

## Writing a provider

Step-by-step for a hypothetical `AnalyticsServiceProvider`.

### 1. Decide what to bind

```text
AnalyticsTracker — main service, takes:
  - GoogleAnalyticsConfig (autowireable)
  - Logger (already bound by LoggingServiceProvider, autowireable)

GoogleAnalyticsConfig — needs the GA measurement ID from constants.
```

### 2. Create the provider file

Path: `inc/Providers/AnalyticsServiceProvider.php`

```php
<?php
/**
 * Analytics service bindings.
 *
 * @package rtCamp\Theme\Elementary
 */

declare( strict_types = 1 );

namespace rtCamp\Theme\Elementary\Providers;

use Psr\Container\ContainerInterface;
use rtCamp\Theme\Elementary\Core\Analytics\AnalyticsTracker;
use rtCamp\Theme\Elementary\Core\Analytics\GoogleAnalyticsConfig;
use rtCamp\Theme\Elementary\Framework\Container\Container;
use rtCamp\Theme\Elementary\Framework\Providers\ServiceProvider;

/**
 * Binds the analytics tracker and its config.
 */
class AnalyticsServiceProvider extends ServiceProvider {

    public function register( Container $container ): void {
        // Factory binding for the config — needs a scalar constant.
        $container->set(
            GoogleAnalyticsConfig::class,
            static fn (): GoogleAnalyticsConfig => new GoogleAnalyticsConfig(
                measurement_id: defined( 'ELEMENTARY_GA_MEASUREMENT_ID' )
                    ? ELEMENTARY_GA_MEASUREMENT_ID
                    : '',
            )
        );

        // Tracker is autowireable — its deps (Config + Logger) are both bindable.
        // No binding needed. PHP-DI will autowire it on demand.
    }

    public function boot( ContainerInterface $container ): void {
        $container->get( AnalyticsTracker::class )->register_hooks();
    }

    /**
     * @return array<int, string>
     */
    public function provides(): array {
        return [
            GoogleAnalyticsConfig::class,
            AnalyticsTracker::class,
        ];
    }
}
```

### 3. Register the provider with the kernel

```php
// inc/ThemeKernel.php
protected array $providers = [
    CoreServiceProvider::class,
    AnalyticsServiceProvider::class,   // ← add
];
```

### 4. Done

Next request, the provider runs. `register()` binds the config. `boot()` resolves the tracker (which autowires its deps), then calls `register_hooks()` so the tracker can `add_action('wp_head', …)` or whatever it needs.

---

## Cross-provider dependencies

This is where the two-phase lifecycle pays off. Suppose:

- `LoggingServiceProvider::register()` binds `Logger`.
- `AnalyticsServiceProvider::boot()` resolves `Logger` to pass to a tracker.

Order in `Kernel::$providers`:

```php
protected array $providers = [
    AnalyticsServiceProvider::class,   // declared first
    LoggingServiceProvider::class,     // declared second
];
```

What runs:

1. `AnalyticsServiceProvider::register()` — does not resolve Logger. Fine.
2. `LoggingServiceProvider::register()` — binds Logger.
3. `AnalyticsServiceProvider::boot()` — resolves Logger. **Logger is bound by now.** Fine.
4. `LoggingServiceProvider::boot()`.

The order in which providers are **declared** doesn't matter for resolving cross-provider services in `boot()`. Only `register()` runs first across all providers.

If you find yourself needing a provider's `register()` to depend on another provider's `register()` having already run, reorder them in `$providers`. That's the only case where declaration order matters.

---

## Provider best practices

1. **One concern per provider.** `CoreServiceProvider` is intentionally tiny. Resist the urge to dump every binding into a single `AppServiceProvider`.
2. **Factory closures are stateless.** Never reference `$this` in a closure passed to `set()`. PHP-DI may serialise the closure for compilation; closures referencing provider state will break.
3. **No hook registration in `register()`.** WordPress hook calls have side effects on global state. Phase 1 is for binding only.
4. **Boot is idempotent or guarded.** If your `boot()` does something costly, make sure it can't double-run. The kernel already guards against double boot at the kernel level, but provider-level guards are cheap.
5. **`provides()` is documentation.** Fill it in honestly. It's not used by the framework today, but it's the cheapest way to give other devs an overview of what the provider owns.
6. **Avoid stateful providers.** A provider's job is to wire things into the container. Don't store services on `$this`; resolve them from the container in `boot()` when you need them.

---

## Anti-patterns

| Pattern | Why it's wrong | What to do instead |
|---|---|---|
| Calling `$container->get()` in `register()` | Bindings from other providers may not exist yet | Move resolution to `boot()` |
| Adding WordPress hooks in `register()` | Side effects belong in `boot()`, not bindings | Move hook wiring to `boot()` or to the service's `register_hooks()` |
| Putting the service's hook callbacks directly in the provider | Provider becomes a god class | Let the service own its hook callbacks; provider just resolves it |
| Storing the container on the provider as a property | Tight coupling, harder to test | Resolve services in `boot()` from the parameter |
| Using a provider for a class that could be auto-discovered | Unnecessary ceremony | Move it under `inc/Modules/` and extend the relevant abstract |

---

## Testing providers

Providers are units like everything else. Test them in isolation by giving them a fresh container.

```php
namespace rtCamp\Theme\Elementary\Tests\Unit\Providers;

use rtCamp\Theme\Elementary\Framework\Container\Container;
use rtCamp\Theme\Elementary\Providers\CoreServiceProvider;
use rtCamp\Theme\Elementary\Core\Assets;
use rtCamp\Theme\Elementary\Tests\Unit\UnitTestCase;

class CoreServiceProviderTest extends UnitTestCase {

    /** @test */
    public function test_register_binds_assets(): void {
        $container = Container::build();
        $provider  = new CoreServiceProvider();

        $provider->register( $container );

        $this->assertTrue( $container->has( Assets::class ) );
    }

    /** @test */
    public function test_provides_lists_bound_classes(): void {
        $this->assertContains(
            Assets::class,
            ( new CoreServiceProvider() )->provides()
        );
    }
}
```

Integration tests for the kernel-level wiring already cover the `boot()` phase implicitly (see `tests/php/Integration/ThemeKernelTest.php`).

---

## See also

- The kernel that runs your providers → [Architecture Overview § Boot sequence](02-architecture-overview.md#the-boot-sequence)
- The container API your providers call into → [Dependency Injection](03-dependency-injection.md)
- Module discovery, the other half of the hybrid model → [Modules & Auto-Discovery](05-modules-and-discovery.md)
