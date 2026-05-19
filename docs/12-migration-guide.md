# 12. Migration Guide: Singletons → DI

If you're porting code from a pre-refactor branch (or any classic WordPress theme that uses the `Singleton` pattern everywhere), this is your playbook. Each section is one mechanical refactor you can apply to a single class at a time.

The end state for every legacy class is the same:

- No `use Singleton`.
- Dependencies declared in the constructor.
- Lifecycle owned by a `ServiceProvider` (for services with config) or auto-discovered as a `ModuleInterface` (for boilerplate features).

You can migrate one class at a time. Mixed states are fine during the transition because `Main::get_instance()` still resolves through the kernel even if some classes are still singletons.

---

## Decision tree

Before touching code, answer these:

```text
Q1: Does the class take any configuration?
    (build paths, version strings, API keys, feature flags)
   ├── Yes → migrate as a service. Bind via ServiceProvider.
   └── No, only autowireable typed deps → can be auto-discovered as a Module.

Q2: Does the class extend one of the framework abstracts after migration?
    (AbstractPostType, AbstractTaxonomy, AbstractBlockExtension, etc.)
   ├── Yes → move under inc/Modules/, extend the abstract, drop the Singleton.
   └── No → keep under inc/Core/, bind via a ServiceProvider.

Q3: Anyone calls Class::get_instance() from outside?
   ├── Yes, only Main → easy, refactor Main too.
   ├── Yes, lots of places → leave a tiny deprecation shim
   │                          (see "Shimming legacy callers" below).
   └── No → delete the Singleton trait outright.
```

---

## The two refactor shapes

### Shape A: legacy singleton → DI-managed service

Before:

```php
namespace rtCamp\Theme\Elementary\Core;

use rtCamp\Theme\Elementary\Framework\Traits\Singleton;
use rtCamp\Theme\Elementary\Framework\Traits\AssetLoaderTrait;

class Assets {

    use AssetLoaderTrait;
    use Singleton;

    protected function __construct() {
        $this->setup_hooks();
    }

    public function setup_hooks(): void {
        add_action( 'wp_enqueue_scripts', [ $this, 'register_assets' ] );
        add_action( 'wp_enqueue_scripts', [ $this, 'enqueue_assets' ] );
    }

    public function register_assets(): void {
        $this->register_script( 'core-navigation', 'js/frontend/core-navigation.js' );
    }
    // ...
}

// Wired by:
Assets::get_instance();
```

After:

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
    }
    // ...
}
```

Plus a provider:

```php
// inc/Providers/CoreServiceProvider.php
public function register( Container $container ): void {
    $container->set(
        Assets::class,
        static fn (): Assets => new Assets(
            ELEMENTARY_THEME_BUILD_DIR,
            ELEMENTARY_THEME_BUILD_URI,
        )
    );
}

public function boot( ContainerInterface $container ): void {
    $container->get( Assets::class )->register_hooks();
}
```

### Shape B: legacy singleton → auto-discovered module

Before:

```php
namespace rtCamp\Theme\Elementary\Modules\BlockExtensions;

use rtCamp\Theme\Elementary\Framework\Traits\Singleton;
use WP_HTML_Tag_Processor;

class MediaTextInteractive {

    use Singleton;

    protected function __construct() {
        $this->setup_hooks();
    }

    public function setup_hooks(): void {
        add_filter( 'render_block_core/button',  [ $this, 'render_block_core_button' ], 10, 2 );
        add_filter( 'render_block_core/columns', [ $this, 'render_block_core_columns' ], 10, 2 );
        add_filter( 'render_block_core/video',   [ $this, 'render_block_core_video' ], 10, 2 );
    }

    public function render_block_core_button( string $content, array $block ): string { /* ... */ }
    public function render_block_core_columns( string $content, array $block ): string { /* ... */ }
    public function render_block_core_video( string $content, array $block ): string { /* ... */ }
}

// Wired by:
MediaTextInteractive::get_instance();
```

After: three separate classes, each extending `AbstractBlockExtension`. Each is auto-discovered, nothing wires them.

```php
namespace rtCamp\Theme\Elementary\Modules\BlockExtensions;

use rtCamp\Theme\Elementary\Framework\Abstracts\AbstractBlockExtension;
use WP_HTML_Tag_Processor;

class MediaTextButton extends AbstractBlockExtension {

    public function get_block_name(): string   { return 'core/button'; }
    public function get_marker_class(): string { return 'elementary-media-text-interactive'; }

    protected function transform( string $block_content, array $block ): string {
        $p = new WP_HTML_Tag_Processor( $block_content );
        $p->next_tag();
        $p->set_attribute( 'data-wp-on--click', 'actions.play' );
        return $p->get_updated_html();
    }
}
```

`MediaTextColumns` and `MediaTextVideo` follow the same pattern. The original `MediaTextInteractive` class is **deleted entirely** — its job is now distributed across the three module classes.

This is the canonical example of why the framework prefers many small modules over one big god-class. Each module is independently testable, independently disable-able (`can_register()`), and lives next to the block it modifies.

---

## Six-step migration playbook

Mechanical steps you can apply to any singleton:

### Step 1: inventory the class

Open the file. Note:

- What constants / global state does the constructor read? (these become constructor params)
- What hooks does `setup_hooks()` add? (these go into the new `register_hooks()`)
- Who calls `Class::get_instance()` from outside? (`grep -r 'Class::get_instance()' .`)

### Step 2: pick the shape (A or B above)

Use the decision tree at the top of this doc.

### Step 3: rewrite the class

For Shape A:

- Remove `use Singleton`.
- Change `protected function __construct()` to a public constructor that takes the dependencies as parameters.
- Implement `Framework\Contracts\Registrable`.
- Rename `setup_hooks()` → `register_hooks()` (or, if you prefer to keep both, have `register_hooks()` call `$this->setup_hooks()`).
- Remove any hook-registering code from the constructor body.

For Shape B:

- Remove `use Singleton`.
- Extend the relevant abstract from `inc/Framework/Abstracts/`.
- Implement only the abstract template methods.
- Delete `setup_hooks()` — the abstract owns hook registration.
- If the original class handled multiple blocks/hooks, **split into multiple subclasses**.

### Step 4: wire it

For Shape A: add a binding in a service provider.

For Shape B: drop the file under `inc/Modules/<group>/` and you're done. No wiring needed.

### Step 5: update callers

If any callers used `OldClass::get_instance()`:

- For the small number of callers that were inside the same class (now a module), just replace with `$this`.
- For external callers, replace with `Main::get_instance()->get_container()->get( NewClass::class )`. This is the migration shim. Eventually those callers should be refactored to inject `NewClass` via constructor too — but that's a separate refactor.

### Step 6: tests

- Move existing tests from the old location to under `tests/php/Unit/...` matching the new namespace.
- Replace any `OldClass::get_instance()` calls in tests with `new NewClass( … )` or `$container->get( NewClass::class )`.
- For each non-trivial method, add at minimum:
  - A hook-registration assertion (`Actions\expectAdded(...)`).
  - A behaviour test (capture WP function calls or assert output strings).

---

## Shimming legacy callers

When external code (or a third-party plugin you don't control) calls `OldClass::get_instance()`, you can't just delete the method overnight. Leave a small shim:

```php
namespace rtCamp\Theme\Elementary\Modules\BlockExtensions;

use rtCamp\Theme\Elementary\Main;

/**
 * @deprecated Use Main::get_instance()->get_container()->get(MediaTextButton::class).
 *             Scheduled for removal in v2.0.
 */
class MediaTextInteractive {

    public static function get_instance(): self {
        @trigger_error(
            'MediaTextInteractive::get_instance() is deprecated. Resolve from container instead.',
            E_USER_DEPRECATED
        );
        // Return a stub for back-compat; new code should not depend on the methods.
        return new self();
    }
}
```

The shim should:

1. Be `@deprecated` in the docblock.
2. Call `trigger_error(... E_USER_DEPRECATED)` so the deprecation surfaces in logs.
3. Have a deletion timeline in the comment.

When the deprecation log has been silent for a release cycle, delete the shim.

---

## What not to do

| Anti-pattern | Why bad | What to do instead |
|---|---|---|
| Keep `use Singleton` "for now" on every migrated class | Defeats the whole point of the refactor. New code stays untestable. | Remove `use Singleton` on each migrated class. Use the shim only where external callers exist. |
| Put the container instance on a static property | Brings back the global-state problem the singleton had. | Inject what you need via constructor. |
| Make every migrated class implement `ContainerAware` | Service-locator pattern hidden in DI clothing. | Inject specific dependencies via constructor. Use `ContainerAware` only when truly necessary. |
| Skip writing tests for migrated classes | "It used to work" doesn't justify not testing the new shape | Each migrated class gets a unit test before merge. |
| Migrate everything in one giant PR | Impossible to review. Likely to introduce bugs in unrelated code. | One class per PR. The framework supports mixed states. |

---

## Migration progress tracking

A simple inventory file in `docs/` (or a tracking issue) helps with multi-week migrations:

```markdown
# Singleton migration tracker

- [x] inc/Core/Assets.php → Shape A (Provider) — PR #42
- [x] inc/Modules/BlockExtensions/MediaTextInteractive.php → Shape B (split into 3) — PR #43
- [ ] inc/Core/Analytics/Tracker.php → Shape A
- [ ] inc/Modules/Admin/SettingsPage.php → Shape B
```

Tick them off as PRs land.

---

## Worked example: migrating `MediaTextInteractive`

This is the exact migration that was applied during the refactor. Diff:

**Removed:**

```
inc/Modules/BlockExtensions/MediaTextInteractive.php       (~110 lines)
```

**Added:**

```
inc/Modules/BlockExtensions/MediaTextButton.php            (~35 lines)
inc/Modules/BlockExtensions/MediaTextColumns.php           (~45 lines)
inc/Modules/BlockExtensions/MediaTextVideo.php             (~35 lines)
inc/Framework/Abstracts/AbstractBlockExtension.php         (already existed)
```

**Tests:**

```
tests/php/Unit/Modules/BlockExtensions/MediaTextButtonTest.php
tests/php/Unit/Modules/BlockExtensions/MediaTextColumnsTest.php
tests/php/Unit/Modules/BlockExtensions/MediaTextVideoTest.php
tests/php/Integration/Modules/BlockExtensions/MediaTextButtonTest.php
```

**Callers updated:**

```
inc/Main.php — removed block_extensions() method (the old setup point)
```

Each new module is ~35 lines vs. the original's ~110-line god-class. The total LOC went up slightly, but every line is now independently testable.

---

## See also

- The end state every migration is aiming for → [Architecture Overview](02-architecture-overview.md)
- The legacy `Singleton` trait and why it exists → [Traits § Singleton](07-traits.md#singleton-legacy)
- DI fundamentals → [Dependency Injection](03-dependency-injection.md)
- Test patterns for migrated classes → [Testing](08-testing.md)
