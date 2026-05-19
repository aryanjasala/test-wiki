# 8. Testing

The theme ships **two PHPUnit configurations** corresponding to two test styles:

| Style | Config | Bootstrap | What runs | Speed |
|-------|--------|-----------|-----------|-------|
| **Unit** | `phpunit-unit.xml.dist` | `tests/bootstrap-unit.php` | Pure PHP, Brain Monkey stubs for WP. No DB. | Fast (sub-second). |
| **Integration** | `phpunit.xml.dist` | `tests/bootstrap.php` | Real WordPress via `wp-phpunit`. Real DB. | Slow (seconds to minutes). |

You should be writing tests **at both levels**, but biased heavily toward unit tests. They run on every save and catch most regressions.

---

## Running tests

```bash
composer test:unit            # Brain Monkey suite
composer test:integration     # WP integration suite (needs wp-env or WP_TESTS_DIR)
composer test                 # both
composer test:coverage        # HTML coverage report at ./coverage/unit/
```

Direct invocation:

```bash
./vendor/bin/phpunit -c phpunit-unit.xml.dist
./vendor/bin/phpunit                          # uses phpunit.xml.dist
./vendor/bin/phpunit --filter ContainerTest
```

---

## Where tests live

```text
tests/
├── bootstrap.php                  ← integration bootstrap (loads WordPress)
├── bootstrap-unit.php             ← unit bootstrap (Composer autoload only)
└── php/
    ├── TestCase.php               ← integration base class (extends WP_UnitTestCase)
    ├── Unit/
    │   ├── UnitTestCase.php       ← unit base class (Brain Monkey + Mockery)
    │   ├── Fixtures/              ← shared test doubles (excluded from suite)
    │   └── Framework/
    │       ├── Container/
    │       ├── Module/
    │       ├── Abstracts/
    │       └── Providers/
    └── Integration/
        ├── MainTest.php
        ├── ThemeKernelTest.php
        ├── Core/
        └── Modules/
```

Mirror the source layout under `Unit/` and `Integration/`. A class at `inc/Foo/Bar.php` gets tests at `tests/php/Unit/Foo/BarTest.php` and / or `tests/php/Integration/Foo/BarTest.php`.

---

## Unit tests (Brain Monkey)

[Brain Monkey](https://github.com/Brain-WP/BrainMonkey) is a small library that stubs WordPress functions and provides expectation helpers for actions and filters. Combined with PHP-DI, it lets you test framework code in pure isolation.

### Base class

```php
namespace rtCamp\Theme\Elementary\Tests\Unit;

use Brain\Monkey;
use Mockery\Adapter\Phpunit\MockeryPHPUnitIntegration;
use PHPUnit\Framework\TestCase;

abstract class UnitTestCase extends TestCase {

    use MockeryPHPUnitIntegration;

    protected function setUp(): void {
        parent::setUp();
        Monkey\setUp();
        Monkey\Functions\stubs( [ /* __, esc_html, … */ ] );
    }

    protected function tearDown(): void {
        Monkey\tearDown();
        parent::tearDown();
    }
}
```

Every unit test extends this class. The base class:

- Boots Brain Monkey (`Monkey\setUp()`).
- Stubs a set of common WordPress utility functions (`__`, `esc_html`, `sanitize_title`, etc.) so your code doesn't crash trying to call them.
- Wires Mockery's PHPUnit integration so verifying mock expectations happens automatically in `tearDown`.

### The two patterns you'll use 90% of the time

#### Pattern A: assert that a hook gets added

```php
use Brain\Monkey\Actions;

public function test_register_hooks_attaches_init_action(): void {
    $post_type = new ArticlePostType();

    Actions\expectAdded( 'init' )
        ->once()
        ->with( [ $post_type, 'register_post_type' ] );

    $post_type->register_hooks();
}
```

Filters have the same pattern with `Brain\Monkey\Filters\expectAdded`.

#### Pattern B: stub a WordPress function and capture its arguments

```php
use Brain\Monkey\Functions;

public function test_register_post_type_calls_wp_with_slug_and_args(): void {
    $post_type = new ArticlePostType();

    $captured = null;
    Functions\when( 'register_post_type' )->alias(
        function ( string $slug, array $args ) use ( &$captured ): void {
            $captured = compact( 'slug', 'args' );
        }
    );

    $post_type->register_post_type();

    $this->assertSame( 'article', $captured['slug'] );
    $this->assertTrue( $captured['args']['public'] );
}
```

`Functions\when('foo')->alias(...)` replaces the global `foo()` with your closure. The closure can capture state via a `use (&$ref)` for later assertions.

If you just want the function to return a fixed value:

```php
Functions\when( 'wp_get_theme' )->justReturn( $fake_theme_object );
```

### Anonymous classes don't work with Brain Monkey

Brain Monkey validates class names when you pass a callback like `[$obj, 'method']` to `expectAdded`. Anonymous classes have names like `Foo@anonymous file:line$id` which it rejects.

**Use named fixture classes**, not anonymous classes. Put them under `tests/php/Unit/Fixtures/` and import them.

The framework ships several pre-built fixtures under `tests/php/Unit/Fixtures/FakeModuleDir/` for testing the loader.

### Mocking with Mockery

For interface-based dependencies, Mockery is the standard tool:

```php
use Mockery;

public function test_welcome_email_calls_mailer(): void {
    $mailer = Mockery::mock( Mailer::class );
    $mailer->shouldReceive( 'send' )
        ->once()
        ->with( 'jane@example.com', 'Welcome' );

    $email = new WelcomeEmail( $mailer );
    $email->send( 'jane@example.com' );

    // MockeryPHPUnitIntegration verifies expectations in tearDown.
}
```

Mockery expectations are verified automatically thanks to the `MockeryPHPUnitIntegration` trait on `UnitTestCase`.

---

## Mocking via the container

When testing something that takes a `Container`, the most powerful pattern is to **override bindings in a fresh container**. This works because `Container::set()` happily replaces an existing binding.

```php
use rtCamp\Theme\Elementary\Framework\Container\Container;

public function test_kernel_uses_injected_logger(): void {
    $container = Container::build();
    $fake_logger = Mockery::mock( Logger::class );
    $fake_logger->shouldReceive( 'info' )->once();

    $container->set( Logger::class, $fake_logger );

    $kernel = new ThemeKernel( $container );
    $kernel->boot();
    // anything that resolved Logger got the mock
}
```

This is the framework's main argument for DI over singletons. Singletons cannot be swapped in tests; DI bindings can.

---

## Integration tests (WP_UnitTestCase)

Use these when the thing you're testing is **inherently coupled to a real WordPress instance**:

- Anything that calls `wp_register_*` and you want to see the actual registration.
- Anything that fires a DB query.
- Block extensions that need `WP_HTML_Tag_Processor`.
- Boot-time behaviour of `ThemeKernel` and `Main`.

### Base class

```php
namespace rtCamp\Theme\Elementary\Tests;

use WP_UnitTestCase;

abstract class TestCase extends WP_UnitTestCase {}
```

`WP_UnitTestCase` is provided by the `wp-phpunit` composer dev dependency. It manages a real (transactional) WordPress test database between tests.

### Setup options

Integration tests need a running WordPress test environment. Pick one:

| Option | Setup |
|--------|-------|
| `wp-env` (recommended) | `npm run wp-env:start` (if your `package.json` has it) — Docker-based, isolated. |
| `WP_TESTS_DIR` env var | Pre-existing `wordpress-tests-lib` install on disk. Set the env var, run phpunit. |

The bootstrap (`tests/bootstrap.php`) auto-detects either of these.

### Example

```php
namespace rtCamp\Theme\Elementary\Tests\Integration\Core;

use rtCamp\Theme\Elementary\Core\Assets;
use rtCamp\Theme\Elementary\Tests\TestCase;

class AssetsTest extends TestCase {

    /** @test */
    public function test_register_hooks_attaches_wp_enqueue_scripts(): void {
        $assets = new Assets( ELEMENTARY_THEME_BUILD_DIR, ELEMENTARY_THEME_BUILD_URI );
        $assets->register_hooks();

        $this->assertNotFalse(
            has_action( 'wp_enqueue_scripts', [ $assets, 'register_assets' ] )
        );
    }
}
```

Integration tests use **real** `add_action`, `has_action`, `register_post_type`. No mocking required.

---

## Fixtures

Shared test doubles live under `tests/php/Unit/Fixtures/`. The fixture directory is **excluded from the test suite** so PHPUnit doesn't try to run fixture files as tests.

Naming conventions:

```text
Fixtures/
├── FakeProviderA.php         ← named "Fake" + role
├── FakeProviderB.php
├── FakeKernel.php
└── FakeModuleDir/            ← scoped collection of fixtures, often a module dir
    ├── EarlyModule.php
    ├── LateModule.php
    ├── SkippedModule.php
    └── NotAModule.php
```

**Don't reuse production classes as fixtures.** Always build a dedicated fixture. Production classes change for production reasons and shouldn't get warped by test-only requirements.

---

## What to test

For a typical module (e.g. an `AbstractBlockExtension` subclass):

- ✅ Metadata: `get_block_name()`, `get_marker_class()` return the expected strings.
- ✅ Hook registration: `register_hooks()` adds the right filter at the right priority. (Brain Monkey)
- ✅ Gate logic: `maybe_transform()` passes through when the marker class is absent.
- ✅ Transform logic: when the marker class is present, the output contains the expected attributes / classes.
- ❌ Don't test that `WP_HTML_Tag_Processor::next_tag()` works — that's WordPress's job.

For a service provider:

- ✅ `register()` binds the expected service ids.
- ✅ `provides()` matches what's actually bound.
- ❌ Don't test `boot()` in isolation — its job is to call into other services. Test the **integration** at the kernel level instead.

For the container:

- Already covered by `ContainerTest`. Don't re-test the container in feature tests.

---

## Test data builders

If you find yourself constructing the same object with the same arguments in many tests, extract a builder:

```php
final class RecipeBuilder {
    private string $title = 'Untitled';
    private string $cuisine = 'italian';

    public static function aRecipe(): self { return new self(); }
    public function titled( string $title ): self { $clone = clone $this; $clone->title = $title; return $clone; }
    public function ofCuisine( string $c ): self { $clone = clone $this; $clone->cuisine = $c; return $clone; }
    public function build(): Recipe {
        return new Recipe( $this->title, $this->cuisine );
    }
}

// In a test:
$recipe = RecipeBuilder::aRecipe()->titled( 'Lasagna' )->ofCuisine( 'italian' )->build();
```

Place builders next to the production class's tests, not under `Fixtures/`. They are test-internal.

---

## Coverage

The unit suite generates HTML coverage at `./coverage/unit/`:

```bash
composer test:coverage
open coverage/unit/index.html
```

PHPStan's level 8 + ~78 unit assertions catch most regressions. Don't chase 100% coverage; aim for the framework layer (`inc/Framework/`) at ~90% and the theme layer at ~70%. Integration tests bump effective coverage further.

---

## Common pitfalls

| Symptom | Cause | Fix |
|---------|-------|-----|
| `InvalidName: 'X@anonymous …' is not a valid class name` | Brain Monkey rejecting an anonymous class | Extract to a named fixture class under `Fixtures/` |
| `WP_HTML_Tag_Processor not available` | Running a block-extension test in the unit suite | Add `markTestSkipped()` and move the behaviour test to Integration |
| `Container has not been set on …` | Calling `get_container()` on a `ContainerAwareTrait` user without calling `set_container()` first | Resolve the class through the container, not via `new`, or call `set_container()` manually in the test |
| `Function add_action() does not exist` (in a unit test) | Forgot to extend `UnitTestCase` (the base sets up Brain Monkey stubs) | Make the test class extend `UnitTestCase` |
| `Service "X" not found in container.` | The service isn't bound in the fresh container | Either bind it in the test or use the kernel's container |

---

## See also

- The container API used in mocking → [Dependency Injection](03-dependency-injection.md)
- Provider testing patterns → [Service Providers § Testing providers](04-service-providers.md#testing-providers)
- Brain Monkey docs (external) → <https://giuseppe-mazzapica.gitbook.io/brain-monkey/>
- Mockery docs (external) → <https://docs.mockery.io/>
