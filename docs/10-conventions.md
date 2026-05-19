# 10. Conventions

The rules below are **not opinions**. They are enforced by phpcs, phpstan, or the framework's own assumptions about how things connect together. Breaking them either fails CI or breaks autowiring at runtime.

If you find yourself wanting to break a convention, open a discussion first.

---

## File organisation

```text
inc/
├── Framework/                 ← Upstream code. Don't edit lightly.
│   ├── Abstracts/             ← AbstractFoo.php
│   ├── Contracts/             ← Interface names: nouns or "-able" suffixes
│   ├── Container/
│   ├── Exceptions/            ← XException.php
│   ├── Module/
│   ├── Providers/
│   ├── Traits/                ← XTrait.php  (or just XTrait for short-named ones)
│   └── Kernel.php
├── Core/                      ← Theme's first-class services (used by providers)
├── Providers/                 ← Theme service providers
├── Modules/                   ← Auto-discovered features, grouped by kind
│   ├── PostTypes/
│   ├── Taxonomies/
│   ├── BlockExtensions/
│   ├── Rest/
│   └── Shortcodes/
├── helpers/                   ← Procedural helpers, loaded via composer "files"
├── Autoloader.php             ← Composer autoload bootstrap (don't touch)
├── Main.php                   ← Singleton facade (don't touch)
└── ThemeKernel.php            ← Kernel + module paths (edit when adding providers)
```

Rules:

- **One class per file.** PSR-4 autoload requires it.
- **File name = class name = namespace tail.** `inc/Modules/PostTypes/Article.php` declares `class Article` in `namespace rtCamp\Theme\Elementary\Modules\PostTypes`.
- **No procedural code in class files.** Procedural helpers go to `inc/helpers/` and are loaded via composer's `"autoload"."files"` array.
- **Sub-folders inside `inc/Modules/` are for grouping only.** The loader walks recursively; there's no semantic meaning to the folder layout.

---

## Namespacing

The theme's root namespace is `rtCamp\Theme\Elementary`. Sub-namespaces mirror the directory structure under `inc/`.

| File path | Namespace |
|-----------|-----------|
| `inc/Main.php` | `rtCamp\Theme\Elementary` |
| `inc/Core/Assets.php` | `rtCamp\Theme\Elementary\Core` |
| `inc/Modules/PostTypes/Article.php` | `rtCamp\Theme\Elementary\Modules\PostTypes` |
| `inc/Framework/Abstracts/AbstractPostType.php` | `rtCamp\Theme\Elementary\Framework\Abstracts` |

Tests follow the same pattern under `Tests\`:

| Test file path | Namespace |
|----------------|-----------|
| `tests/php/Unit/Framework/Container/ContainerTest.php` | `rtCamp\Theme\Elementary\Tests\Unit\Framework\Container` |
| `tests/php/Integration/Core/AssetsTest.php` | `rtCamp\Theme\Elementary\Tests\Integration\Core` |

---

## Naming

| Element | Convention | Example |
|---------|-----------|---------|
| Classes | `PascalCase` | `Article`, `AbstractPostType`, `CoreServiceProvider` |
| Interfaces | Noun or `-able` suffix | `Registrable`, `Bootable`, `ModuleInterface` |
| Abstracts | `Abstract` prefix | `AbstractPostType`, `AbstractBlockExtension` |
| Traits | `Trait` suffix | `AssetLoaderTrait`, `ContainerAwareTrait` |
| Service providers | `ServiceProvider` suffix | `CoreServiceProvider`, `SecurityServiceProvider` |
| Exceptions | `Exception` suffix | `ContainerException`, `ModuleException` |
| Methods | `snake_case` (WordPress convention) | `get_slug`, `register_hooks`, `enqueue_assets` |
| Properties | `snake_case` | `$build_dir`, `$module_paths` |
| Constants | `UPPER_SNAKE_CASE` | `ELEMENTARY_THEME_VERSION` |
| Hook names | `snake_case` with theme prefix | `elementary_theme_module_registered` |

PHPCS will complain if you camelCase a method name. The WordPress-Core ruleset requires `snake_case` for both methods and properties.

---

## PHP version & language features

Minimum supported PHP: **8.2**. You can use:

- ✅ Readonly properties (`public readonly string $name;`)
- ✅ Constructor promotion (`public function __construct( private Foo $foo ) {}`)
- ✅ Named arguments (`new Bar( name: 'x', count: 3 )`)
- ✅ Enums (`enum Status: string { case Active = 'active'; }`)
- ✅ First-class callable syntax (`$this->method(...)`)
- ✅ `match` expressions
- ✅ `never` return type
- ✅ Intersection types (`Foo&Bar` in 8.1+, 8.2 expands these)

PHPStan is configured at **level 8** with WordPress-aware stubs. `phpstan-baseline.neon` is intentionally empty; new code is expected to pass without baseline entries.

---

## Type annotations

Every method should have parameter types and a return type. Examples:

```php
// ✅ Good
public function get_slug(): string { return 'article'; }

// ✅ Good — explicit even when "obvious"
public function transform( string $html, array $block ): string { /* ... */ }

// ❌ Not allowed
public function transform( $html, $block ) { /* ... */ }
```

Generic array types via phpdoc:

```php
/**
 * @return array<int, ModuleInterface>
 */
public function get_modules(): array;

/**
 * @param array<string, mixed> $block Parsed block data.
 */
protected function transform( string $html, array $block ): string;
```

PHPStan reads phpdoc for generics. Don't skip them; they catch real bugs.

For slugs and tags that WordPress demands be lowercase non-empty strings, use the phpdoc combined type:

```php
/**
 * @return non-empty-string&lowercase-string
 */
abstract public function get_slug(): string;
```

---

## `declare(strict_types = 1)`

Every PHP file in `inc/` and `tests/` starts with:

```php
<?php
/**
 * <Short description>.
 *
 * @package rtCamp\Theme\Elementary
 */

declare( strict_types = 1 );

namespace rtCamp\Theme\Elementary\…;
```

Strict types prevents PHP from silently coercing `int` to `string`, etc. Combined with PHPStan level 8, this catches most type bugs at static-analysis time.

---

## Documentation

phpcs requires docblocks for:

- File-level (with `@package`).
- Every class, interface, trait.
- Every method.
- Every property.

Minimum acceptable docblock:

```php
/**
 * One short sentence describing what the thing does.
 */
public function do_something(): void {}
```

For methods with non-trivial parameters or return types, document them:

```php
/**
 * Apply the transform if the marker class is present.
 *
 * @param string               $block_content Rendered block HTML.
 * @param array<string, mixed> $block         Parsed block data.
 */
public function maybe_transform( string $block_content, array $block ): string {}
```

**Don't restate the obvious.** A method called `get_slug` doesn't need a docblock that says "Get the slug". Spend the docblock budget on the **why** or on non-obvious behavioural notes.

Internal links between docs use `{@see ClassName::method()}` so IDEs can navigate.

---

## Hook naming

Custom actions and filters fired by theme code use the prefix `elementary_theme_`:

```php
do_action( 'elementary_theme_module_registered', $module );
do_action( 'elementary_theme_kernel_booted', $kernel );
apply_filters( 'elementary_theme_asset_version', $version, $handle );
```

Don't use `wp_` or generic names — those collide with WordPress core and other plugins.

---

## Hook registration

All hook registration happens in `register_hooks()`. No `add_action` / `add_filter` calls in:

- Constructors.
- The top level of any file.
- Helper functions.

This rule exists so the framework can call `register_hooks()` exactly once at the right time. Inline hook registration breaks lifecycle assumptions and makes the surface area invisible.

---

## Imports

- Use the `use` keyword to import classes at the top of the file. Don't reference fully-qualified names in code unless they're used exactly once.
- Group imports: vendor first, framework second, theme third. Optional but helps readability.
- Don't import unused symbols — PHPStan warns. (PHPCS won't, but the editor's diagnostic will.)

```php
// ✅
use Brain\Monkey\Functions;
use Psr\Container\ContainerInterface;
use rtCamp\Theme\Elementary\Framework\Container\Container;
use rtCamp\Theme\Elementary\Framework\Providers\ServiceProvider;

class MyProvider extends ServiceProvider {
    // ...
}
```

---

## When to use a trait vs an abstract vs an interface

| Need | Reach for |
|------|-----------|
| Many unrelated classes need the same behaviour (e.g. asset loading helpers) | **Trait** |
| Many classes share a structural template with overridable hooks (e.g. CPTs all register on `init`) | **Abstract** |
| The framework needs to detect "implements this contract" at boot time | **Interface** + abstract or trait |
| You're tempted to use multiple inheritance | **Composition** (inject a helper class) |

The 80/20 of the framework: abstracts for module shapes, interfaces for contracts the loader checks, traits for cross-cutting helpers, classes for everything else.

---

## Hot tips

- **Promote constructor parameters.** `public function __construct( private string $name ) {}` is shorter and clearer than declaring a property and assigning it manually.
- **Use `readonly` for value objects.** Once a value object is constructed, its fields shouldn't change. `readonly` makes that explicit and prevents accidents.
- **`array_replace_recursive` over `array_merge` for nested config.** The abstracts use `array_replace_recursive` so subclass overrides can deep-merge into defaults.
- **Avoid `static::class` outside of trait code.** Inside a trait, `static::class` gives you the consuming class. Inside a regular class, just write the class name.

---

## CI gates

Before any PR can merge, the following must pass:

```bash
composer phpstan          # static analysis, level 8
composer phpcs            # coding standards
composer test:unit        # unit suite
composer test:integration # integration suite (where applicable)
```

`composer phpcs:fix` auto-fixes most style violations.

If you're authoring a tool change (linter config, new abstract, new contract), update **this file** alongside the change.

---

## See also

- The exact lint configs → [`phpcs.xml.dist`](../phpcs.xml.dist), [`phpstan.neon.dist`](../phpstan.neon.dist)
- Testing conventions → [Testing](08-testing.md)
- Why certain things are the way they are → [Architecture Overview](02-architecture-overview.md)
