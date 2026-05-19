# 13. Glossary

Quick-reference definitions of every term that shows up across these docs. Sorted alphabetically. When in doubt, this is the canonical meaning.

---

### Abstract

A PHP class declared with the `abstract` keyword. Cannot be instantiated directly; serves as a base for subclasses. In this codebase, abstracts live under `inc/Framework/Abstracts/` and provide template-method scaffolding for common feature shapes (post types, taxonomies, etc.).

### Autoloader

The mechanism that loads PHP class files on demand based on namespace/path conventions. The theme uses **Composer's PSR-4 autoloader**, configured in `composer.json` under `autoload.psr-4`.

### Autowiring

The container's ability to automatically construct an object by inspecting its constructor's parameter types and resolving them recursively. PHP-DI's autowiring is enabled by default in `Container::build()`. See [Dependency Injection § How autowiring picks what to inject](03-dependency-injection.md#how-autowiring-picks-what-to-inject).

### Binding (container)

The association between an id (usually a class name) and a concrete value or factory. Set via `Container::set()`. PHP-DI uses bindings to know what to return when `get()` is called.

### Boot (framework)

The lifecycle phase where the kernel registers all providers, fires their `boot()` methods, and runs module auto-discovery. Triggered by `Kernel::boot()`. After boot, every WP hook the theme cares about has been registered.

### Brain Monkey

A PHPUnit testing library ([repo](https://github.com/Brain-WP/BrainMonkey)) that stubs WordPress functions so unit tests can run without loading WordPress. Used by the unit suite (`phpunit-unit.xml.dist`).

### Class-string (PHPStan)

A phpdoc pseudo-type meaning "a string that names a real class". Useful when a parameter accepts class names: `@param class-string<Foo> $class`. PHPStan verifies the call sites pass real class names.

### Compiled container

A performance optimisation where PHP-DI emits a single PHP file containing the resolved dependency graph. Enabled via `Container::build(compile: true)`. Not used by default in the theme.

### Composer

PHP's dependency manager. Runs `composer install` to fetch packages declared in `composer.json` into `vendor/`. Also generates the autoloader.

### Container

The DI container. In this theme, the `Framework\Container\Container` class wraps PHP-DI behind a thin PSR-11 facade. The kernel builds one container per request and uses it for all service resolution.

### Contract

An interface in `inc/Framework/Contracts/`. The five contracts are `Registrable`, `ModuleInterface`, `ServiceProviderInterface`, `Bootable`, `ContainerAware`. Implementing a contract tells the framework "I participate in this lifecycle".

### Dependency injection (DI)

The practice of declaring what a class needs in its constructor and letting an external party (the container, or a test) provide those dependencies. The opposite of singleton/service-locator patterns.

### Discovery

The framework's process of finding all classes under a directory that implement `ModuleInterface`. Done by Spatie's `StructureDiscoverer` library, then filtered via reflection. Runs at boot via `ModuleLoader::load()`.

### Factory (container)

A closure bound to an id via `Container::set()` that builds the actual object on demand. Used when autowiring can't supply all constructor parameters (typically scalars). Example: `set(Foo::class, fn() => new Foo($scalar))`.

### Fixture (testing)

A pre-built test object or class used to stand in for a real one during testing. Fixtures live under `tests/php/Unit/Fixtures/` and are excluded from the test suite so PHPUnit doesn't run them as tests.

### Hook

A WordPress mechanism for letting code run at specific moments. Two kinds: **actions** (do something, no return value) and **filters** (transform a value). Hooks are registered with `add_action()` / `add_filter()`. In this framework, hook registration happens in `register_hooks()` methods.

### Hybrid discovery

The framework's pattern of combining explicit service providers (named, ordered) with implicit module discovery (automatic). Services that need configuration use providers; boilerplate features use modules. See [Architecture Overview § Hybrid discovery](02-architecture-overview.md#hybrid-discovery-model).

### Integration test

A test that runs against a real WordPress instance (DB, hooks, functions). Slower than unit tests, but exercises actual WordPress behaviour. Lives under `tests/php/Integration/`. Run via `composer test:integration`.

### Kernel

The application's orchestration class. `Framework\Kernel` is abstract; `ThemeKernel` is the concrete subclass listing providers and module paths. The kernel owns the container and runs the boot sequence.

### Lazy resolution

The container only builds a service when something asks for it (via `get()`). Bindings stored via `set()` with a factory closure are not invoked until needed. Saves memory and startup time.

### Load order

An integer returned by `ModuleInterface::load_order()` that controls the order in which modules register their hooks. Lower runs first. Default 10. Taxonomies default to 9 so they register before post types. See [Modules & Auto-Discovery § load_order](05-modules-and-discovery.md#load_order).

### Main

The singleton facade (`inc/Main.php`) that `functions.php` boots. Wraps `ThemeKernel`. **The only sanctioned singleton in the codebase.** Exists so WordPress's procedural bootstrap has a stable global handle.

### Mockery

A PHP mocking library ([docs](https://docs.mockery.io/)) used by the unit suite to build test doubles for interfaces and classes. Integrated into the test base class.

### Module

A class implementing `Framework\Contracts\ModuleInterface`, typically by extending one of the abstracts. Auto-discovered by the loader from `Kernel::$module_paths`. Each module is responsible for registering its own WordPress hooks via `register_hooks()`.

### Module path

A directory listed in `Kernel::$module_paths` that the `ModuleLoader` scans for `ModuleInterface` implementations. Defaults to `inc/Modules/` in `ThemeKernel`.

### PHP-DI

The DI container library ([php-di.org](https://php-di.org/)) used under the hood. Wrapped by `Framework\Container\Container`. Provides autowiring, attribute-based injection, factory bindings, and optional compilation.

### PHPStan

A PHP static analyser ([phpstan.org](https://phpstan.org/)). The theme runs at **level 8** (very strict) with the WordPress and PHPUnit extensions. Configured in `phpstan.neon.dist`.

### PHPCS (PHP_CodeSniffer)

A coding-standard linter ([github](https://github.com/PHPCSStandards/PHP_CodeSniffer)). The theme combines WordPress-Core, 10up's defaults, and VIP-Go rules. Configured in `phpcs.xml.dist`. Run via `composer phpcs`; auto-fix via `composer phpcs:fix`.

### PSR-4

A PHP autoloading standard ([psr.dev](https://www.php-fig.org/psr/psr-4/)). Maps namespace prefixes to filesystem paths. The theme's mapping: `rtCamp\Theme\Elementary\` → `inc/`.

### PSR-11

The PHP container interface standard ([psr.dev](https://www.php-fig.org/psr/psr-11/)). Defines `ContainerInterface` with `get()` and `has()`. The theme's `Container` implements PSR-11 so it can be swapped with another PSR-11 container without changing consumers.

### Provider

Short for "service provider". A class that groups container bindings and the post-binding setup work. See [Service Providers](04-service-providers.md).

### Registrable

The simplest contract (`Framework\Contracts\Registrable`). Has one method: `register_hooks(): void`. Implemented by every class that wires WordPress hooks. `ModuleInterface` extends `Registrable`.

### Service

An object built and shared via the container. Typically declared via `Container::set()` or autowired. Contrasts with **value objects** (which are constructed at call sites, not via the container).

### Service locator

The anti-pattern where a class reaches into a container to fetch its own dependencies (e.g. `$this->container->get(Mailer::class)`). The framework actively discourages this. Use constructor injection instead. The `ContainerAware` contract exists for the rare legitimate cases.

### Service provider

See [provider](#provider). Implements `Framework\Contracts\ServiceProviderInterface`.

### Singleton

A pattern where a class enforces exactly one instance, accessible via a static method (`Foo::get_instance()`). The `Singleton` trait implements this pattern. **Legacy in this codebase.** Use the container for new code.

### Spatie StructureDiscoverer

A library ([github](https://github.com/spatie/php-structure-discoverer)) that walks a directory and returns the FQCNs of every class declared inside it. The `ModuleLoader` uses it as the discovery primitive.

### Stub (testing)

A simple test double that returns canned data. Brain Monkey's `Functions\when('foo')->justReturn($x)` is a stub for the function `foo()`.

### Template method (pattern)

A design pattern where a base class defines the skeleton of an algorithm and lets subclasses fill in specific steps. The framework's abstracts are all template-method classes: `AbstractPostType::register_hooks()` is the algorithm; `get_slug()` and `args()` are the steps subclasses override.

### Trait

A PHP mechanism for sharing methods across classes without inheritance. The theme uses traits sparingly (`AssetLoaderTrait`, `ContainerAwareTrait`, legacy `Singleton`). See [Traits Catalogue](07-traits.md).

### Two-phase lifecycle (providers)

The convention that every provider's `register()` method runs across all providers **before** any provider's `boot()` runs. Ensures cross-provider bindings are visible by the time anyone resolves them. See [Service Providers § The lifecycle](04-service-providers.md#the-lifecycle).

### Unit test

A test that exercises a class in isolation, mocking out external dependencies. Uses Brain Monkey to stub WordPress. Lives under `tests/php/Unit/`. Run via `composer test:unit`.

### `WP_HTML_Tag_Processor`

A WordPress-core class for safely editing HTML attributes. Preferred over regex for block extensions because it handles edge cases (escaping, malformed HTML, nesting). Available from WordPress 6.2+.

### `WP_UnitTestCase`

The base test class shipped by `wp-phpunit`. Manages a transactional WordPress test database between tests. The theme's `Tests\TestCase` extends it.

### wp-env

A WordPress development environment tool ([docs](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-env/)) that uses Docker to spin up an isolated WordPress install. Useful for running the integration test suite without setting up `wordpress-tests-lib` manually.

### wp-phpunit

A Composer package that ships WordPress's `WP_UnitTestCase` and related test scaffolding so PHPUnit can test WordPress plugins/themes against a real WP install.

---

## See also

- Architecture deep-dive → [Architecture Overview](02-architecture-overview.md)
- How the kernel uses these concepts → [Architecture Overview § Boot sequence](02-architecture-overview.md#the-boot-sequence)
