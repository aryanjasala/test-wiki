# 3. Dependency Injection

The theme uses a **PSR-11 container** (PHP-DI under the hood, wrapped by `Framework\Container\Container`). This page explains:

1. What problem DI solves.
2. The container's API surface.
3. Three binding patterns you'll actually use.
4. How autowiring decides what to inject.
5. When to reach for the container directly (rarely).

You do not need to know any DI theory before reading this. The patterns are simple once you've seen them.

---

## What is dependency injection?

A short definition: **a class declares what it needs in its constructor, and someone else gives it those things**.

Without DI:

```php
class WelcomeEmail {

    public function send( string $to ): void {
        $mailer = Mailer::get_instance();   // ← reaches out to grab a Mailer
        $mailer->send( $to, 'Welcome' );
    }
}
```

With DI:

```php
class WelcomeEmail {

    public function __construct( private Mailer $mailer ) {}

    public function send( string $to ): void {
        $this->mailer->send( $to, 'Welcome' );
    }
}
```

Two visible changes, three invisible wins:

1. **Visible:** `Mailer` is now a constructor parameter. Anyone reading the signature knows `WelcomeEmail` needs a `Mailer`.
2. **Visible:** there's no `Mailer::get_instance()` call inside the method body.
3. **Invisible:** in a test, you can `new WelcomeEmail($fakeMailer)` and pass any fake you want.
4. **Invisible:** you can wire `Mailer` to a different implementation centrally (e.g. an `SmtpMailer` or a `LogMailer`) without editing every consumer.
5. **Invisible:** ordering becomes explicit. If `Mailer` needs an `SmtpConfig`, that's `Mailer`'s constructor parameter; the chain is visible all the way down.

The DI container is the thing that knows how to wire all those constructor parameters together automatically.

---

## The `Container` class

Source: [`inc/Framework/Container/Container.php`](../inc/Framework/Container/Container.php)

```php
namespace rtCamp\Theme\Elementary\Framework\Container;

class Container implements Psr\Container\ContainerInterface {

    // Build a configured container.
    // - autowiring on
    // - attributes on (so #[Inject] etc. work)
    // - optional compilation for production
    public static function build(
        array $definitions = [],
        bool $compile = false,
        ?string $compile_dir = null,
    ): self;

    // PSR-11
    public function get( string $id ): mixed;
    public function has( string $id ): bool;

    // Bind a value or factory.
    public function set( string $name, mixed $value ): void;

    // Always returns a fresh instance (ignores singleton bindings).
    public function make( string $name, array $parameters = [] ): mixed;

    // Invoke a callable with autowired dependencies.
    public function call( callable|array|string $callable, array $parameters = [] ): mixed;

    // Escape hatch — return the underlying PHP-DI container.
    public function delegate(): DI\Container;
}
```

You'll mostly call `get`, `set`, and `make`. `call` is occasionally useful in providers. `delegate()` is an escape hatch for advanced integrations — avoid it in normal code.

---

## The three binding patterns

### Pattern 1: autowiring (no binding at all)

If your service has a constructor with type-hinted dependencies, **you don't need to register it at all**.

```php
// inc/Core/EmailValidator.php
class EmailValidator {

    public function __construct( private DnsLookup $dns ) {}

    public function validate( string $email ): bool {
        return $this->dns->is_resolvable( substr( $email, strpos( $email, '@' ) + 1 ) );
    }
}

// elsewhere
$validator = $container->get( EmailValidator::class );
// PHP-DI sees EmailValidator's constructor wants DnsLookup, autowires it.
// Returns a shared instance — every subsequent get() returns the same object.
```

By default, PHP-DI shares instances. Two calls to `$container->get(EmailValidator::class)` give you the **same** object.

If you need a fresh instance every time, use `make()`:

```php
$one = $container->make( EmailValidator::class );
$two = $container->make( EmailValidator::class );
assert( $one !== $two );
```

### Pattern 2: factory binding

When autowiring can't figure something out — typically because a constructor parameter is a scalar (string, int, array) — bind a closure that builds the object.

```php
$container->set(
    Assets::class,
    static fn (): Assets => new Assets(
        ELEMENTARY_THEME_BUILD_DIR,
        ELEMENTARY_THEME_BUILD_URI,
    )
);
```

PHP-DI runs the closure once, caches the result, and returns the same instance on subsequent `get()` calls.

You can also have the closure depend on the container:

```php
$container->set(
    Mailer::class,
    static function ( Container $c ): Mailer {
        $config = $c->get( SmtpConfig::class );
        return new SmtpMailer( $config );
    }
);
```

The closure's parameters are themselves autowired by PHP-DI when it's invoked.

### Pattern 3: value binding

For simple values (strings, ints, arrays), just call `set()`:

```php
$container->set( 'theme.version', ELEMENTARY_THEME_VERSION );
$container->set( 'theme.support.features', [
    'wp-block-styles',
    'post-thumbnails',
] );
```

A service can then consume them via the container or via factory bindings. Note that string IDs are sometimes more ergonomic than class IDs for configuration values.

---

## How autowiring picks what to inject

PHP-DI's autowiring follows two rules:

1. **For a typed parameter** (`Foo $foo`), resolve `$container->get(Foo::class)`.
2. **For a parameter with a default value** (`int $priority = 10`), use the default if nothing is bound.

Untyped parameters and scalar parameters with no default **cannot be autowired**. Either:

- Give them a default value, **or**
- Bind the class via a factory closure that supplies the value explicitly.

```php
// Autowires fine — Logger is class-typed.
class A { public function __construct( Logger $logger ) {} }

// Autowires fine — default value.
class B { public function __construct( int $retries = 3 ) {} }

// Cannot autowire — $name has no default and is not class-typed.
class C { public function __construct( string $name ) {} }
// ^ this requires:
$container->set( C::class, static fn () => new C( 'fixed-value' ) );
```

`Assets` is the canonical example of pattern 3: its constructor takes two strings, so it needs a factory binding in `CoreServiceProvider`.

---

## Singleton scope (the default) vs `make()`

PHP-DI defaults to **shared instances** — once a class is resolved, the same object is returned forever. That's almost always what you want.

The exception is when you genuinely need a new instance every time:

```php
// One Logger shared across the request.
$container->get( Logger::class );

// A fresh Modal every time someone asks — modal state shouldn't leak across calls.
$container->make( Modal::class );
```

The `ModuleLoader` uses `make()` precisely because each discovered module needs to be its own object (otherwise re-running the loader would mutate previous instances).

---

## When to reach for the container directly

**Almost never.** If you find yourself calling `Container::get()` from somewhere other than the very top of the call graph, that's a smell.

Acceptable places to use the container:

- Inside `ServiceProvider::register()` or `boot()`.
- Inside `Kernel::register_modules()` (already done for you).
- In tests, to set up overrides.

Unacceptable places:

- Inside a service method body. Inject the dependency through the constructor.
- Inside a hook callback. Inject the dependency through the constructor.
- Inside an abstract base class. The abstract should not know about the container.

The rule of thumb: **if a class needs `$container`, ask why it doesn't just take what it needs as a constructor parameter instead**.

The one legitimate use of `Container` as a dependency is when the consuming class genuinely doesn't know its dependencies in advance — a generic dispatcher, a plugin host, a CLI registry. Those rare cases use the `ContainerAware` contract.

---

## A worked example: registering Assets

This is the full flow as it happens at runtime. Trace through it once and you'll have a complete mental model of how providers and the container collaborate.

```php
// 1. Kernel calls register_providers() at boot.
$provider = $container->make( CoreServiceProvider::class );

// 2. CoreServiceProvider::register() runs:
$container->set(
    Assets::class,
    static fn (): Assets => new Assets(
        ELEMENTARY_THEME_BUILD_DIR,
        ELEMENTARY_THEME_BUILD_URI,
    ),
);

// 3. Nothing built yet. The closure is just stored.

// 4. Kernel calls boot_providers().
//    CoreServiceProvider::boot() runs:
$assets = $container->get( Assets::class );
// ↑ NOW the closure fires, Assets is instantiated and cached.

$assets->register_hooks();
// ↑ Assets adds its WP hooks. The wiring is complete.

// 5. Some other code asks for Assets later. The cached instance is returned.
$same_assets = $container->get( Assets::class );
assert( $assets === $same_assets ); // true
```

The closure is **lazy** — it doesn't run until someone first calls `get()`. This is why you can register hundreds of providers without paying for services no request ever needs.

---

## Container errors

When something goes wrong:

| Exception | Meaning | Fix |
|-----------|---------|-----|
| `ContainerException` ("Service X not found") | You called `get($id)` for an id that has no binding and isn't a valid class name. | Either bind it (`set`), or check your spelling. |
| `ContainerException` ("Failed to resolve X: …") | Autowiring couldn't satisfy a dependency. The wrapped exception explains what was missing. | Usually a scalar parameter that needs a factory binding. |
| `ContainerException` ("Failed to make X: …") | `make()` couldn't build a fresh instance. Same root causes as resolve failures. | Check the underlying `DependencyException`. |

All container failures are wrapped in `Framework\Exceptions\ContainerException`, which itself implements `Psr\Container\ContainerExceptionInterface`. You can catch either.

---

## Compiled container (production)

PHP-DI supports compiling the container to a single PHP file for performance. Enable it at build time:

```php
$container = Container::build(
    definitions: [],
    compile: true,
    compile_dir: WP_CONTENT_DIR . '/cache/elementary-container',
);
```

This is **not** enabled by default and there's no automatic detection of "production vs dev". If you want compilation, opt in at the `ThemeKernel` level. For most themes, autowiring is fast enough that compilation is premature optimisation.

---

## Further reading

- The provider lifecycle in detail → [Service Providers](04-service-providers.md)
- How modules use the container behind the scenes → [Modules & Auto-Discovery](05-modules-and-discovery.md)
- Replacing services with mocks → [Testing § Mocking via the container](08-testing.md#mocking-via-the-container)
- PHP-DI upstream docs → <https://php-di.org/doc/>
