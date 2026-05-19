# 1. Getting Started

This page gets you from "freshly cloned repo" to "module of yours running on the front-end" in about 15 minutes.

If you have never worked with WordPress block themes before, that is fine — you do not need to know any of WordPress's older theme conventions. The framework hides most of them.

---

## Prerequisites

| Tool | Version | Why |
|------|---------|-----|
| PHP | ≥ 8.2 | The framework relies on readonly promoted properties, `mixed` returns, `readonly`-friendly autowiring. |
| Composer | ≥ 2.5 | PHP dependency management. |
| Node | ≥ 18 | Asset pipeline (Webpack via `@wordpress/scripts`). |
| `wp-env` *(optional)* | latest | Easiest way to run the integration test suite locally. |

You do **not** need a running WordPress install to do framework work. The unit suite is pure PHP + Brain Monkey and runs offline.

---

## Install

```bash
# from the theme root: app/public/wp-content/themes/theme-elementary
composer install
npm install
```

`composer install` resolves PHP-DI, Spatie's class discoverer, PSR-11, Brain Monkey, Mockery, PHPStan, and PHPCS.

`npm install` resolves the build pipeline. You can skip it if you're only touching PHP.

---

## Commands

The most important commands you'll use day-to-day:

```bash
# Run the pure-PHP unit suite (Brain Monkey, no WordPress). Fast.
composer test:unit

# Run the WordPress integration suite (needs wp-env or WP_TESTS_DIR).
composer test:integration

# Both at once.
composer test

# Generate an HTML coverage report for the unit suite at ./coverage/unit/
composer test:coverage

# Static analysis (level 8, WordPress + PHPUnit extensions).
composer phpstan

# Coding standards (10up + WordPress-Core + VIP-Go).
composer phpcs
composer phpcs:fix     # auto-fix what's auto-fixable

# Asset pipeline.
npm run start          # webpack watch
npm run build:prod     # production build
```

After every change, the bare minimum is `composer test:unit && composer phpstan`. If either fails, treat the change as not done.

---

## The 30-second tour

```text
theme-elementary/
├── functions.php          ← WP entry point. Defines constants, requires autoload, boots Main.
├── inc/
│   ├── Main.php           ← Singleton facade. Builds + boots ThemeKernel.
│   ├── ThemeKernel.php    ← Lists providers and module paths.
│   ├── Autoloader.php     ← Composer autoload bootstrap.
│   ├── Framework/         ← Upstream-owned base layer (DO NOT modify lightly).
│   │   ├── Container/     ← PHP-DI facade.
│   │   ├── Contracts/     ← Interfaces: Registrable, ModuleInterface, ServiceProviderInterface.
│   │   ├── Abstracts/     ← Base classes for CPTs, taxonomies, block extensions, REST, shortcodes.
│   │   ├── Providers/     ← ServiceProvider abstract base.
│   │   ├── Module/        ← ModuleLoader (auto-discovery).
│   │   ├── Traits/        ← AssetLoaderTrait, ContainerAwareTrait, Singleton (legacy).
│   │   ├── Exceptions/    ← FrameworkException, ContainerException, ModuleException.
│   │   └── Kernel.php     ← Abstract application kernel.
│   ├── Core/              ← Theme-level first-class services: Assets, ThemeSupport.
│   ├── Providers/         ← Theme-level service providers: CoreServiceProvider.
│   ├── Modules/           ← Auto-discovered features. Drop new modules under here.
│   │   └── BlockExtensions/
│   │       ├── MediaTextButton.php
│   │       ├── MediaTextColumns.php
│   │       └── MediaTextVideo.php
│   └── helpers/           ← Procedural helpers loaded via composer autoload "files".
├── tests/
│   ├── bootstrap.php          ← Integration bootstrap (WP test runner).
│   ├── bootstrap-unit.php     ← Unit bootstrap (Composer autoload only).
│   └── php/
│       ├── TestCase.php       ← Integration base (extends WP_UnitTestCase).
│       ├── Unit/              ← Pure unit tests.
│       └── Integration/       ← WordPress integration tests.
├── docs/                  ← You are here.
├── templates/, parts/, patterns/, styles/   ← Block theme assets.
└── assets/, src/, webpack.config.js         ← Asset pipeline.
```

---

## Hello, module

Goal: add a block extension that adds a CSS class to every `core/paragraph` block whose `className` includes `highlight-paragraph`.

### Step 1: write the module

Create `inc/Modules/BlockExtensions/HighlightParagraph.php`:

```php
<?php
/**
 * Highlight paragraph block extension.
 *
 * @package rtCamp\Theme\Elementary
 */

declare( strict_types = 1 );

namespace rtCamp\Theme\Elementary\Modules\BlockExtensions;

use rtCamp\Theme\Elementary\Framework\Abstracts\AbstractBlockExtension;
use WP_HTML_Tag_Processor;

/**
 * Adds an `is-highlighted` class to opted-in paragraph blocks.
 */
class HighlightParagraph extends AbstractBlockExtension {

	public function get_block_name(): string {
		return 'core/paragraph';
	}

	public function get_marker_class(): string {
		return 'highlight-paragraph';
	}

	/**
	 * @param string               $block_content Rendered block HTML.
	 * @param array<string, mixed> $block         Parsed block data.
	 */
	protected function transform( string $block_content, array $block ): string {
		$p = new WP_HTML_Tag_Processor( $block_content );
		$p->next_tag();
		$p->add_class( 'is-highlighted' );

		return $p->get_updated_html();
	}
}
```

### Step 2: that's the whole thing

You don't register it anywhere. You don't add it to a list. The next time WordPress boots, the `ModuleLoader` discovers your class under `inc/Modules/`, sees it implements `ModuleInterface` (via `AbstractBlockExtension`), instantiates it through the DI container, and calls `register_hooks()`.

The `render_block_core/paragraph` filter is now active.

### Step 3: write a unit test

Create `tests/php/Unit/Modules/BlockExtensions/HighlightParagraphTest.php`:

```php
<?php
declare( strict_types = 1 );

namespace rtCamp\Theme\Elementary\Tests\Unit\Modules\BlockExtensions;

use rtCamp\Theme\Elementary\Modules\BlockExtensions\HighlightParagraph;
use rtCamp\Theme\Elementary\Tests\Unit\UnitTestCase;

/**
 * HighlightParagraph test coverage.
 */
class HighlightParagraphTest extends UnitTestCase {

	protected function setUp(): void {
		parent::setUp();
		if ( ! class_exists( 'WP_HTML_Tag_Processor' ) ) {
			$this->markTestSkipped( 'WP_HTML_Tag_Processor not available in unit suite.' );
		}
	}

	/** @test */
	public function test_block_metadata(): void {
		$ext = new HighlightParagraph();
		$this->assertSame( 'core/paragraph', $ext->get_block_name() );
		$this->assertSame( 'highlight-paragraph', $ext->get_marker_class() );
	}

	/** @test */
	public function test_passes_through_without_marker(): void {
		$ext  = new HighlightParagraph();
		$html = '<p>hello</p>';
		$block = [ 'attrs' => [ 'className' => 'other' ] ];

		$this->assertSame( $html, $ext->maybe_transform( $html, $block ) );
	}
}
```

```bash
composer test:unit
```

You should see one new passing test (one skipped if you're running without `WP_HTML_Tag_Processor`).

### Step 4: verify in WordPress

If you have wp-env running:

```bash
npm run wp-env:start
composer test:integration
```

That's the complete development loop. The same pattern works for custom post types, taxonomies, shortcodes, and REST endpoints — only the abstract base class changes.

Read [Modules & Auto-Discovery](05-modules-and-discovery.md) next to understand exactly what the loader did, or jump to the [Recipes](09-recipes.md) for copy-paste templates of each module type.

---

## Where to go next

- New to the architecture? → [Architecture Overview](02-architecture-overview.md)
- Need to wire a service that takes config (paths, version)? → [Service Providers](04-service-providers.md)
- Want the canonical examples for each module type? → [Recipes](09-recipes.md)
- Going to refactor legacy singletons? → [Migration Guide](12-migration-guide.md)
