# 6. Abstracts Reference

The framework ships five abstract base classes. Each one:

- Already implements `ModuleInterface`, so subclasses are auto-discoverable.
- Wires the right WordPress hook in `register_hooks()`.
- Exposes a handful of template methods you override to fill in the specifics.
- Provides defaults for everything else.

You'll write subclasses of these for **almost every feature in the theme**. This page is the canonical reference: signatures, defaults, override points, examples.

| Abstract | What you override | What it wires |
|----------|-------------------|---------------|
| [`AbstractPostType`](#abstractposttype) | `get_slug`, `get_singular_label`, `get_plural_label` | `init` → `register_post_type` |
| [`AbstractTaxonomy`](#abstracttaxonomy) | + `get_object_types` | `init` → `register_taxonomy` (load_order 9) |
| [`AbstractBlockExtension`](#abstractblockextension) | `get_block_name`, `get_marker_class`, `transform()` | `render_block_{name}` filter, gated by class |
| [`AbstractRestController`](#abstractrestcontroller) | `get_namespace`, `get_rest_base`, `register_routes()` | `rest_api_init` |
| [`AbstractShortcode`](#abstractshortcode) | `get_tag`, `render()` | `init` → `add_shortcode` |

All abstracts live in [`inc/Framework/Abstracts/`](../inc/Framework/Abstracts/).

---

## `AbstractPostType`

Source: [`inc/Framework/Abstracts/AbstractPostType.php`](../inc/Framework/Abstracts/AbstractPostType.php)

### Required methods

```php
/**
 * @return non-empty-string&lowercase-string
 */
abstract public function get_slug(): string;

abstract public function get_singular_label(): string;
abstract public function get_plural_label(): string;
```

### Defaults you can override

```php
public function get_menu_icon(): string;              // 'dashicons-admin-post'
public function can_register(): bool;                 // true
public function load_order(): int;                    // 10
protected function args(): array;                     // []
protected function labels(): array;                   // []
```

`get_args()` merges `default_args()` with `args()`. `get_labels()` merges WP's standard labels with anything you return from `labels()`.

### Default args

```php
[
    'public'       => true,
    'show_in_rest' => true,
    'has_archive'  => true,
    'menu_icon'    => $this->get_menu_icon(),
    'labels'       => $this->get_labels(),
    'supports'     => [ 'title', 'editor', 'thumbnail', 'excerpt' ],
]
```

### Example: a public, REST-enabled CPT with a custom slug

```php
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
            'rewrite'       => [ 'slug' => 'articles' ],
            'menu_position' => 5,
            'taxonomies'    => [ 'category', 'post_tag' ],
        ];
    }
}
```

### Example: a private/internal CPT, hidden from REST

```php
class AuditLog extends AbstractPostType {

    public function get_slug(): string           { return 'audit-log'; }
    public function get_singular_label(): string { return 'Audit Log'; }
    public function get_plural_label(): string   { return 'Audit Logs'; }

    public function can_register(): bool {
        return is_admin(); // only need it in wp-admin
    }

    protected function args(): array {
        return [
            'public'              => false,
            'show_ui'             => true,
            'show_in_menu'        => true,
            'show_in_rest'        => false,
            'exclude_from_search' => true,
            'publicly_queryable'  => false,
            'capability_type'     => 'post',
            'capabilities'        => [
                'create_posts' => 'do_not_allow', // entries created via code only
            ],
            'map_meta_cap'        => true,
            'supports'            => [ 'title', 'editor' ],
        ];
    }
}
```

### Tips

- Slugs should be lowercase and use hyphens, not underscores. PHPStan enforces `non-empty-string&lowercase-string`.
- If you need multiple post types that share configuration, give them a shared **trait** that overrides `default_args()` — don't fork the abstract.
- `load_order = 10` is fine for almost every CPT. Override only if a CPT must register before another at the same level.

---

## `AbstractTaxonomy`

Source: [`inc/Framework/Abstracts/AbstractTaxonomy.php`](../inc/Framework/Abstracts/AbstractTaxonomy.php)

### Required methods

```php
abstract public function get_slug(): string;
abstract public function get_singular_label(): string;
abstract public function get_plural_label(): string;

/** @return array<int, string> */
abstract public function get_object_types(): array;
```

### Defaults

```php
public function can_register(): bool;                 // true
public function load_order(): int;                    // 9  ← before post types
protected function default_args(): array;             // see below
protected function args(): array;                     // []
protected function labels(): array;                   // []
```

### Default args

```php
[
    'public'       => true,
    'show_in_rest' => true,
    'hierarchical' => false,
    'labels'       => $this->get_labels(),
]
```

### Example: flat tag-style taxonomy

```php
namespace rtCamp\Theme\Elementary\Modules\Taxonomies;

use rtCamp\Theme\Elementary\Framework\Abstracts\AbstractTaxonomy;

class Topic extends AbstractTaxonomy {

    public function get_slug(): string           { return 'topic'; }
    public function get_singular_label(): string { return 'Topic'; }
    public function get_plural_label(): string   { return 'Topics'; }
    public function get_object_types(): array    { return [ 'post', 'article' ]; }
}
```

### Example: hierarchical category-style taxonomy

```php
class Department extends AbstractTaxonomy {

    public function get_slug(): string           { return 'department'; }
    public function get_singular_label(): string { return 'Department'; }
    public function get_plural_label(): string   { return 'Departments'; }
    public function get_object_types(): array    { return [ 'employee' ]; }

    protected function args(): array {
        return [
            'hierarchical' => true,
            'rewrite'      => [ 'slug' => 'departments', 'hierarchical' => true ],
        ];
    }
}
```

### Tips

- `load_order = 9` is the only reason taxonomies "just work" alongside CPTs. **Don't** override this to `10` or you may register a taxonomy before its post type exists.
- A taxonomy can be attached to multiple post types — return them all from `get_object_types()`.

---

## `AbstractBlockExtension`

Source: [`inc/Framework/Abstracts/AbstractBlockExtension.php`](../inc/Framework/Abstracts/AbstractBlockExtension.php)

The most-used abstract in the current theme. Lets you transform the rendered HTML of a core (or third-party) block when an opt-in `className` is present.

### Required methods

```php
abstract public function get_block_name(): string;
abstract public function get_marker_class(): string;

/**
 * @param string               $block_content Rendered block HTML.
 * @param array<string, mixed> $block         Parsed block data.
 */
abstract protected function transform( string $block_content, array $block ): string;
```

### Defaults

```php
public function can_register(): bool;       // true
public function load_order(): int;          // 10
public function get_priority(): int;        // 10 (filter priority on the WP hook)
protected function should_transform( array $block ): bool;  // matches marker_class
```

### What the abstract does

```php
public function register_hooks(): void {
    add_filter(
        sprintf( 'render_block_%s', $this->get_block_name() ),
        [ $this, 'maybe_transform' ],
        $this->get_priority(),
        2
    );
}

public function maybe_transform( string $block_content, array $block ): string {
    if ( ! $this->should_transform( $block ) ) {
        return $block_content;
    }
    return $this->transform( $block_content, $block );
}
```

`should_transform()` defaults to checking whether `$block['attrs']['className']` contains `get_marker_class()`. Override if you need different gating logic.

### Example: add interactivity to a paragraph

```php
namespace rtCamp\Theme\Elementary\Modules\BlockExtensions;

use rtCamp\Theme\Elementary\Framework\Abstracts\AbstractBlockExtension;
use WP_HTML_Tag_Processor;

class HighlightParagraph extends AbstractBlockExtension {

    public function get_block_name(): string   { return 'core/paragraph'; }
    public function get_marker_class(): string { return 'highlight-paragraph'; }

    protected function transform( string $block_content, array $block ): string {
        $p = new WP_HTML_Tag_Processor( $block_content );
        $p->next_tag();
        $p->add_class( 'is-highlighted' );

        return $p->get_updated_html();
    }
}
```

### Example: gate on a block attribute instead of className

```php
class FeaturedCover extends AbstractBlockExtension {

    public function get_block_name(): string   { return 'core/cover'; }
    public function get_marker_class(): string { return ''; } // unused; we override should_transform

    protected function should_transform( array $block ): bool {
        return ! empty( $block['attrs']['isFeatured'] );
    }

    protected function transform( string $block_content, array $block ): string {
        $p = new WP_HTML_Tag_Processor( $block_content );
        $p->next_tag();
        $p->add_class( 'is-featured-cover' );
        $p->set_attribute( 'data-priority', 'high' );

        return $p->get_updated_html();
    }
}
```

### Tips

- One block extension per file. If you find yourself adding multiple `if` branches inside `transform()`, that's a sign you want two separate classes with different `should_transform()` predicates.
- The default `should_transform()` does a substring match on `className`. If your marker class is `card` and an unrelated block has class `card-deck`, you'll false-positive. Use longer, namespaced marker classes like `elementary-card-feature` to avoid collisions.
- The `WP_HTML_Tag_Processor` API is more robust than regex. Prefer it. If you must do string manipulation, escape your inputs.

---

## `AbstractRestController`

Source: [`inc/Framework/Abstracts/AbstractRestController.php`](../inc/Framework/Abstracts/AbstractRestController.php)

Extends WordPress's `WP_REST_Controller` so you get the full standard API surface, while also being a discoverable module.

### Required methods

```php
abstract public function get_namespace(): string;   // e.g. 'elementary/v1'
abstract public function get_rest_base(): string;   // e.g. 'articles'
abstract public function register_routes(): void;   // inherited from WP_REST_Controller
```

### What the abstract does

```php
public function __construct() {
    $this->namespace = $this->get_namespace();
    $this->rest_base = $this->get_rest_base();
}

public function register_hooks(): void {
    add_action( 'rest_api_init', [ $this, 'register_routes' ] );
}
```

`$this->namespace` and `$this->rest_base` are the same protected fields `WP_REST_Controller` expects.

### Example: a read-only collection endpoint

```php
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
                'time'    => gmdate( 'c' ),
                'version' => ELEMENTARY_THEME_VERSION,
            ]
        );
    }
}
```

### Tips

- Always supply a `permission_callback`. Returning `'__return_true'` is fine for genuinely public endpoints; for anything that exposes private data, use `current_user_can(...)`.
- Sanitise every input via the `args` schema. Don't trust query strings.
- Constructor dependencies work the same as any other module. Inject services through `__construct`.

---

## `AbstractShortcode`

Source: [`inc/Framework/Abstracts/AbstractShortcode.php`](../inc/Framework/Abstracts/AbstractShortcode.php)

### Required methods

```php
/**
 * @return non-empty-string&lowercase-string
 */
abstract public function get_tag(): string;

/**
 * @param array<string, mixed> $atts    Shortcode attributes.
 * @param string|null          $content Enclosed content, null for self-closing.
 */
abstract public function render( array $atts, ?string $content = null ): string;
```

### What the abstract does

```php
public function register_hooks(): void {
    add_action( 'init', [ $this, 'register_shortcode' ] );
}

public function register_shortcode(): void {
    add_shortcode( $this->get_tag(), [ $this, 'render' ] );
}
```

### Example

```php
namespace rtCamp\Theme\Elementary\Modules\Shortcodes;

use rtCamp\Theme\Elementary\Framework\Abstracts\AbstractShortcode;

class CurrentYear extends AbstractShortcode {

    public function get_tag(): string { return 'current_year'; }

    public function render( array $atts, ?string $content = null ): string {
        return gmdate( 'Y' );
    }
}
```

Used in content as `[current_year]`.

### Tips

- Always escape output before returning. Shortcodes inline into the post content unfiltered.
- Use `shortcode_atts()` to normalise attributes:

  ```php
  public function render( array $atts, ?string $content = null ): string {
      $atts = shortcode_atts(
          [ 'format' => 'Y' ],
          $atts,
          $this->get_tag()
      );
      return esc_html( gmdate( $atts['format'] ) );
  }
  ```

---

## Cheat sheet

| I want… | Class to extend | File goes in |
|---------|-----------------|--------------|
| A custom post type | `AbstractPostType` | `inc/Modules/PostTypes/` |
| A taxonomy | `AbstractTaxonomy` | `inc/Modules/Taxonomies/` |
| To modify a core block's markup | `AbstractBlockExtension` | `inc/Modules/BlockExtensions/` |
| A REST endpoint | `AbstractRestController` | `inc/Modules/Rest/` |
| A shortcode | `AbstractShortcode` | `inc/Modules/Shortcodes/` |

If your feature doesn't fit one of these, you have two options:

1. Implement `Framework\Contracts\ModuleInterface` directly in your class.
2. If the new shape would be reused, propose adding a new abstract under `inc/Framework/Abstracts/`. The bar is "we expect three or more subclasses".

---

## See also

- The contract every abstract implements → [Modules & Auto-Discovery](05-modules-and-discovery.md)
- Step-by-step recipes per abstract → [Recipes](09-recipes.md)
- Testing modules built on these abstracts → [Testing](08-testing.md)
