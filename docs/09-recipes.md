# 9. Recipes

Copy-paste solutions for the most common tasks. Each recipe is self-contained — you should be able to follow it without reading any other doc, though the linked references explain the **why**.

| # | Recipe |
|---|--------|
| 1 | [Add a custom post type](#add-a-custom-post-type) |
| 2 | [Add a taxonomy](#add-a-taxonomy) |
| 3 | [Add a block extension](#add-a-block-extension) |
| 4 | [Add a REST endpoint](#add-a-rest-endpoint) |
| 5 | [Add a shortcode](#add-a-shortcode) |
| 6 | [Add a theme-wide service that needs config](#add-a-theme-wide-service-that-needs-config) |
| 7 | [Enqueue a new script or style](#enqueue-a-new-script-or-style) |
| 8 | [Gate a module behind a feature flag](#gate-a-module-behind-a-feature-flag) |
| 9 | [Reorder module registration with `load_order`](#reorder-module-registration-with-load_order) |
| 10 | [Replace a service in a test](#replace-a-service-in-a-test) |

---

## Add a custom post type

**Goal:** create an "Article" CPT with public archive and REST support.

**Reference:** [Abstracts § AbstractPostType](06-abstracts.md#abstractposttype)

### File

`inc/Modules/PostTypes/Article.php`

```php
<?php
/**
 * Article custom post type.
 *
 * @package rtCamp\Theme\Elementary
 */

declare( strict_types = 1 );

namespace rtCamp\Theme\Elementary\Modules\PostTypes;

use rtCamp\Theme\Elementary\Framework\Abstracts\AbstractPostType;

class Article extends AbstractPostType {

    public function get_slug(): string           { return 'article'; }
    public function get_singular_label(): string { return 'Article'; }
    public function get_plural_label(): string   { return 'Articles'; }

    public function get_menu_icon(): string {
        return 'dashicons-media-document';
    }

    protected function args(): array {
        return [
            'rewrite'    => [ 'slug' => 'articles' ],
            'taxonomies' => [ 'category', 'post_tag' ],
        ];
    }
}
```

### Test

`tests/php/Unit/Modules/PostTypes/ArticleTest.php`

```php
<?php
declare( strict_types = 1 );

namespace rtCamp\Theme\Elementary\Tests\Unit\Modules\PostTypes;

use Brain\Monkey\Actions;
use Brain\Monkey\Functions;
use rtCamp\Theme\Elementary\Modules\PostTypes\Article;
use rtCamp\Theme\Elementary\Tests\Unit\UnitTestCase;

class ArticleTest extends UnitTestCase {

    /** @test */
    public function test_register_hooks_attaches_init(): void {
        $cpt = new Article();
        Actions\expectAdded( 'init' )->once()->with( [ $cpt, 'register_post_type' ] );
        $cpt->register_hooks();
    }

    /** @test */
    public function test_args_include_custom_rewrite(): void {
        $args = ( new Article() )->get_args();
        $this->assertSame( 'articles', $args['rewrite']['slug'] );
    }
}
```

That's it. Run `composer test:unit`. Flush permalinks once in WP admin.

---

## Add a taxonomy

**Goal:** create a hierarchical "Department" taxonomy attached to an "Employee" CPT.

**Reference:** [Abstracts § AbstractTaxonomy](06-abstracts.md#abstracttaxonomy)

### File

`inc/Modules/Taxonomies/Department.php`

```php
<?php
declare( strict_types = 1 );

namespace rtCamp\Theme\Elementary\Modules\Taxonomies;

use rtCamp\Theme\Elementary\Framework\Abstracts\AbstractTaxonomy;

class Department extends AbstractTaxonomy {

    public function get_slug(): string           { return 'department'; }
    public function get_singular_label(): string { return 'Department'; }
    public function get_plural_label(): string   { return 'Departments'; }

    public function get_object_types(): array {
        return [ 'employee' ];
    }

    protected function args(): array {
        return [
            'hierarchical' => true,
            'rewrite'      => [ 'slug' => 'departments', 'hierarchical' => true ],
        ];
    }
}
```

The default `load_order = 9` ensures this registers before the Employee CPT, which has the default `10`.

---

## Add a block extension

**Goal:** add `is-card` class and a tracking attribute to any `core/group` block that opts in via `className=elementary-card`.

**Reference:** [Abstracts § AbstractBlockExtension](06-abstracts.md#abstractblockextension)

### File

`inc/Modules/BlockExtensions/CardGroup.php`

```php
<?php
declare( strict_types = 1 );

namespace rtCamp\Theme\Elementary\Modules\BlockExtensions;

use rtCamp\Theme\Elementary\Framework\Abstracts\AbstractBlockExtension;
use WP_HTML_Tag_Processor;

class CardGroup extends AbstractBlockExtension {

    public function get_block_name(): string   { return 'core/group'; }
    public function get_marker_class(): string { return 'elementary-card'; }

    protected function transform( string $block_content, array $block ): string {
        $p = new WP_HTML_Tag_Processor( $block_content );
        $p->next_tag();
        $p->add_class( 'is-card' );
        $p->set_attribute( 'data-component', 'card' );

        return $p->get_updated_html();
    }
}
```

### Unit test

```php
<?php
declare( strict_types = 1 );

namespace rtCamp\Theme\Elementary\Tests\Unit\Modules\BlockExtensions;

use rtCamp\Theme\Elementary\Modules\BlockExtensions\CardGroup;
use rtCamp\Theme\Elementary\Tests\Unit\UnitTestCase;

class CardGroupTest extends UnitTestCase {

    protected function setUp(): void {
        parent::setUp();
        if ( ! class_exists( 'WP_HTML_Tag_Processor' ) ) {
            $this->markTestSkipped( 'Needs WP_HTML_Tag_Processor.' );
        }
    }

    /** @test */
    public function test_passes_through_without_marker(): void {
        $html  = '<div>hi</div>';
        $block = [ 'attrs' => [ 'className' => 'other' ] ];
        $this->assertSame( $html, ( new CardGroup() )->maybe_transform( $html, $block ) );
    }

    /** @test */
    public function test_transforms_when_marker_present(): void {
        $html   = '<div>hi</div>';
        $block  = [ 'attrs' => [ 'className' => 'elementary-card' ] ];
        $result = ( new CardGroup() )->maybe_transform( $html, $block );
        $this->assertStringContainsString( 'is-card', $result );
        $this->assertStringContainsString( 'data-component="card"', $result );
    }
}
```

---

## Add a REST endpoint

**Goal:** expose `GET /wp-json/elementary/v1/health` returning `{ status: 'ok' }`.

**Reference:** [Abstracts § AbstractRestController](06-abstracts.md#abstractrestcontroller)

### File

`inc/Modules/Rest/HealthCheckController.php`

```php
<?php
declare( strict_types = 1 );

namespace rtCamp\Theme\Elementary\Modules\Rest;

use rtCamp\Theme\Elementary\Framework\Abstracts\AbstractRestController;
use WP_REST_Request;
use WP_REST_Response;
use WP_REST_Server;

class HealthCheckController extends AbstractRestController {

    public function get_namespace(): string { return 'elementary/v1'; }
    public function get_rest_base(): string { return 'health'; }

    public function register_routes(): void {
        register_rest_route(
            $this->namespace,
            '/' . $this->rest_base,
            [
                'methods'             => WP_REST_Server::READABLE,
                'callback'            => [ $this, 'check' ],
                'permission_callback' => '__return_true',
            ]
        );
    }

    public function check( WP_REST_Request $request ): WP_REST_Response {
        return new WP_REST_Response(
            [
                'status'  => 'ok',
                'version' => ELEMENTARY_THEME_VERSION,
                'time'    => gmdate( 'c' ),
            ]
        );
    }
}
```

`curl https://example.com/wp-json/elementary/v1/health` after the next boot.

---

## Add a shortcode

**Goal:** `[current_year format="Y"]` outputs the current year (or any date format).

**Reference:** [Abstracts § AbstractShortcode](06-abstracts.md#abstractshortcode)

### File

`inc/Modules/Shortcodes/CurrentYear.php`

```php
<?php
declare( strict_types = 1 );

namespace rtCamp\Theme\Elementary\Modules\Shortcodes;

use rtCamp\Theme\Elementary\Framework\Abstracts\AbstractShortcode;

class CurrentYear extends AbstractShortcode {

    public function get_tag(): string { return 'current_year'; }

    public function render( array $atts, ?string $content = null ): string {
        $atts = shortcode_atts(
            [ 'format' => 'Y' ],
            $atts,
            $this->get_tag()
        );

        return esc_html( gmdate( (string) $atts['format'] ) );
    }
}
```

---

## Add a theme-wide service that needs config

**Goal:** a `RateLimiter` service that takes a max-requests-per-minute integer from a constant.

**Reference:** [Service Providers § Writing a provider](04-service-providers.md#writing-a-provider)

### Service

`inc/Core/RateLimiter.php`

```php
<?php
declare( strict_types = 1 );

namespace rtCamp\Theme\Elementary\Core;

use rtCamp\Theme\Elementary\Framework\Contracts\Registrable;

class RateLimiter implements Registrable {

    public function __construct( private int $max_per_minute ) {}

    public function register_hooks(): void {
        add_filter( 'rest_pre_dispatch', [ $this, 'check' ], 10, 3 );
    }

    public function check( $result, $server, $request ) {
        // … rate-limit logic …
        return $result;
    }
}
```

### Provider

`inc/Providers/SecurityServiceProvider.php`

```php
<?php
declare( strict_types = 1 );

namespace rtCamp\Theme\Elementary\Providers;

use Psr\Container\ContainerInterface;
use rtCamp\Theme\Elementary\Core\RateLimiter;
use rtCamp\Theme\Elementary\Framework\Container\Container;
use rtCamp\Theme\Elementary\Framework\Providers\ServiceProvider;

class SecurityServiceProvider extends ServiceProvider {

    public function register( Container $container ): void {
        $container->set(
            RateLimiter::class,
            static fn (): RateLimiter => new RateLimiter(
                defined( 'ELEMENTARY_RATE_LIMIT_PER_MINUTE' )
                    ? (int) ELEMENTARY_RATE_LIMIT_PER_MINUTE
                    : 60
            )
        );
    }

    public function boot( ContainerInterface $container ): void {
        $container->get( RateLimiter::class )->register_hooks();
    }

    public function provides(): array {
        return [ RateLimiter::class ];
    }
}
```

### Wire it

`inc/ThemeKernel.php`

```php
protected array $providers = [
    CoreServiceProvider::class,
    SecurityServiceProvider::class,   // ← add
];
```

---

## Enqueue a new script or style

**Goal:** add a new frontend script bundled by webpack at `assets/build/js/frontend/widget.js`.

**Reference:** [Traits § AssetLoaderTrait](07-traits.md#assetloadertrait), [Asset Build Process](asset-building-process.md)

### Option A: extend the existing `Assets` class

```php
// inc/Core/Assets.php  — add to register_assets()
public function register_assets(): void {
    $this->register_script( 'core-navigation', 'js/frontend/core-navigation.js' );
    $this->register_script( 'widget', 'js/frontend/widget.js' );     // ← new
    $this->register_style( 'main-style', 'css/frontend/styles.css' );
}

// also enqueue it
public function enqueue_assets(): void {
    wp_enqueue_style( 'main-style' );
    wp_enqueue_script( 'widget' );                                    // ← new
}
```

### Option B: write a separate Assets-style class

When the asset is feature-scoped (only enqueue on certain pages), create a new module.

```php
namespace rtCamp\Theme\Elementary\Modules\Assets;

use rtCamp\Theme\Elementary\Framework\Contracts\ModuleInterface;
use rtCamp\Theme\Elementary\Framework\Traits\AssetLoaderTrait;

class WidgetAsset implements ModuleInterface {

    use AssetLoaderTrait;

    public function __construct() {
        $this->build_dir = ELEMENTARY_THEME_BUILD_DIR;
        $this->build_uri = ELEMENTARY_THEME_BUILD_URI;
    }

    public function can_register(): bool { return ! is_admin(); }
    public function load_order(): int    { return 10; }

    public function register_hooks(): void {
        add_action( 'wp_enqueue_scripts', [ $this, 'enqueue' ] );
    }

    public function enqueue(): void {
        if ( ! is_singular( 'product' ) ) {
            return;
        }
        $this->register_script( 'widget', 'js/frontend/widget.js' );
        wp_enqueue_script( 'widget' );
    }
}
```

---

## Gate a module behind a feature flag

**Goal:** the analytics tracker should only run when `ELEMENTARY_ENABLE_ANALYTICS` is defined and true.

```php
public function can_register(): bool {
    return defined( 'ELEMENTARY_ENABLE_ANALYTICS' ) && ELEMENTARY_ENABLE_ANALYTICS;
}
```

That's it. `can_register()` is consulted right before `register_hooks()`. If it returns false, no hooks fire.

For more complex gates (capability checks, date ranges, A/B test buckets), put the logic inside `can_register()`. Keep it side-effect-free — it should be safe to call multiple times.

---

## Reorder module registration with `load_order`

**Goal:** make `DisableEmojis` run before everything else so its `remove_action` calls land before any code that depends on the emoji feature.

```php
class DisableEmojis implements ModuleInterface {

    public function can_register(): bool { return true; }
    public function load_order(): int    { return 5; }   // ← lower than the default 10

    public function register_hooks(): void {
        remove_action( 'wp_head', 'print_emoji_detection_script', 7 );
        remove_action( 'admin_print_scripts', 'print_emoji_detection_script' );
        remove_action( 'wp_print_styles', 'print_emoji_styles' );
        remove_action( 'admin_print_styles', 'print_emoji_styles' );
    }
}
```

Conventional ranges: 5 = early, 9 = before post types, 10 = default, 20+ = late. Don't sprinkle arbitrary numbers; pick from the conventions.

---

## Replace a service in a test

**Goal:** the unit under test depends on a `Mailer`; you want the test to verify that `send()` was called without actually sending mail.

**Reference:** [Testing § Mocking via the container](08-testing.md#mocking-via-the-container)

```php
use Mockery;
use rtCamp\Theme\Elementary\Framework\Container\Container;
use rtCamp\Theme\Elementary\Tests\Unit\UnitTestCase;

class WelcomeEmailIntegrationTest extends UnitTestCase {

    /** @test */
    public function test_send_invokes_mailer(): void {
        $container = Container::build();

        // Override the binding the kernel would normally provide.
        $mailer = Mockery::mock( Mailer::class );
        $mailer->shouldReceive( 'send' )
            ->once()
            ->with( 'jane@example.com', Mockery::any() );

        $container->set( Mailer::class, $mailer );

        // Resolve the system under test from the container so it gets the mock.
        $email = $container->make( WelcomeEmail::class );
        $email->send( 'jane@example.com' );
    }
}
```

The key trick: **build the system under test through the container** (`$container->make(...)`), not via `new WelcomeEmail(...)`. That way every dependency is resolved through the container and your override takes effect.

---

## See also

- For non-recipe how-tos and rules, → [Conventions](10-conventions.md)
- For "I tried the recipe and it broke" → [Troubleshooting](11-troubleshooting.md)
- For "I'm migrating a legacy singleton" → [Migration Guide](12-migration-guide.md)
