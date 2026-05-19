# 11. Troubleshooting

Errors you're likely to hit, what they mean, and how to fix them. Search this page first before opening an issue.

---

## Boot-time errors

### `Class 'rtCamp\Theme\Elementary\Autoloader' not found`

**Cause:** `inc/Autoloader.php` exists but Composer's `vendor/autoload.php` is missing or corrupt.

**Fix:**

```bash
composer install
```

If that doesn't work:

```bash
rm -rf vendor composer.lock
composer install
```

### Admin notice: "Autoloader file missing. Please run composer install."

**Cause:** `Autoloader::autoload()` couldn't find `vendor/autoload.php`. The notice is the framework's graceful failure.

**Fix:** same as above. Run `composer install` inside the theme directory (`app/public/wp-content/themes/theme-elementary`).

### `Fatal error: Uncaught rtCamp\Theme\Elementary\Framework\Exceptions\ModuleException: Module directory does not exist: …`

**Cause:** `ThemeKernel::$module_paths` lists a directory that doesn't exist on disk.

**Fix:** check `inc/ThemeKernel.php`. The default is `ELEMENTARY_THEME_TEMP_DIR . '/inc/Modules'`. If you added a custom path, confirm it actually exists. Common pitfalls:

- Typo in the path.
- Path computed from a constant that isn't defined yet at the time the kernel constructs.
- Wrong slash direction on Windows (use forward slashes).

---

## Container errors

### `ContainerException: Service "X" not found in container.`

**Cause:** Someone called `$container->get('X')` but `X` is neither a bound id nor an autowireable class name.

Common reasons:

1. The id is a string (`'foo.bar'`) that nobody bound — typo or missing provider.
2. The class name has a typo.
3. You're resolving inside a provider's `register()` instead of `boot()`. Bindings from other providers aren't in place yet during `register()`.

**Fix:**

- Verify spelling.
- If the dependency comes from another provider, move the resolution into `boot()`.
- If the dependency needs custom construction (scalar params), bind it via a factory closure.

### `ContainerException: Failed to resolve "X": Entry "Y" cannot be resolved.`

**Cause:** Autowiring chained — `X` depends on `Y`, but `Y` has a constructor parameter PHP-DI can't satisfy. The wrapped exception explains which parameter.

**Fix:** find the unsatisfiable parameter (usually a scalar like `string $api_key` with no default). Either:

- Give it a default value (`string $api_key = ''`).
- Bind the class via a factory closure that supplies the value:

  ```php
  $container->set( Y::class, static fn () => new Y( $config['api_key'] ) );
  ```

### `ContainerException: Failed to make "X": …`

Same root cause family as the resolve errors, but triggered via `make()` (always-fresh-instance path). Use the same fixes.

### Cycle detected during autowiring

**Cause:** A → B → A in the dependency graph. PHP-DI can't resolve circular dependencies.

**Fix:** break the cycle. Usually one of:

- One of the two classes shouldn't depend on the other (refactor).
- Use a method injection (`set_logger(Logger $logger)` on a setter) instead of a constructor parameter.
- Introduce a third class that both depend on.

---

## Module discovery errors

### My module isn't being discovered

Checklist, in order:

1. **File exists under a `$module_paths` directory?** Default is `inc/Modules/`. `ls inc/Modules/.../YourClass.php` to confirm.
2. **Namespace matches the path?** `inc/Modules/Foo/Bar.php` must declare `namespace rtCamp\Theme\Elementary\Modules\Foo;`. PSR-4 autoload depends on this.
3. **File name matches the class name?** `Bar.php` must declare `class Bar`. Case-sensitive on Linux.
4. **Class implements `ModuleInterface`?** Either directly or by extending one of the abstracts. Check `class_implements(YourClass::class)`.
5. **Class is concrete?** Abstract classes, interfaces, and traits are skipped by the loader. Drop the `abstract` keyword.
6. **`can_register()` returns true?** A `false` return means it's discovered but its hooks never register.
7. **No PHP fatal error in the file?** Run `php -l inc/Modules/Foo/Bar.php` to syntax-check.

If still missing, the loader fires `do_action('elementary_theme_module_registered', $module)` on each successful registration. Inspect the list:

```php
add_action( 'elementary_theme_kernel_booted', function ( $kernel ) {
    error_log( print_r(
        array_map( fn( $m ) => $m::class, $kernel->get_module_loader()->get_modules() ),
        true
    ) );
} );
```

### A taxonomy is failing to register because its post type isn't ready

**Cause:** Both registered at `load_order = 10` and the post type happened to register first.

**Fix:** `AbstractTaxonomy` defaults to `load_order = 9` precisely to avoid this. If you overrode it, set it back to `9` (or any value below the post type's order).

---

## Hook / WordPress integration

### My module's `register_hooks()` ran but the hook doesn't fire

Common causes:

1. **Wrong hook name.** Triple-check the spelling. `wp_enqueue_scripts` not `wp_enqueue_script`.
2. **Hook fires before module registration.** The framework runs all module `register_hooks()` during `functions.php` evaluation. If you're trying to wire a hook that has already fired (e.g. `muplugins_loaded`), you're too late. Use a later hook.
3. **Conditional logic skipped registration.** Re-verify `can_register()` returns true under the conditions you're testing.
4. **A different plugin/theme removed your filter.** Check `remove_action` / `remove_filter` calls elsewhere.

### `WP_HTML_Tag_Processor` is `null` or returns broken HTML

**Cause:** Always call `$p->next_tag()` before reading or mutating. The cursor starts before the first tag.

**Fix:**

```php
$p = new WP_HTML_Tag_Processor( $html );
$p->next_tag();              // ← required
$p->set_attribute( 'class', 'x' );
return $p->get_updated_html();
```

If you need to mutate multiple tags, call `next_tag()` in a loop with an optional bookmark / selector.

---

## Test failures

### `InvalidName: 'X@anonymous …' is not a valid class name`

**Cause:** Brain Monkey rejects anonymous classes when validating `[$obj, 'method']` style callbacks (see [Testing § Anonymous classes don't work](08-testing.md#anonymous-classes-dont-work-with-brain-monkey)).

**Fix:** extract the anonymous class to a named fixture under `tests/php/Unit/Fixtures/...` or `tests/php/Unit/.../<ClassName>TestFixture/`.

### `Function add_action() does not exist`

**Cause:** You're running a test against a class that calls `add_action()` directly, but the test class doesn't extend `UnitTestCase` (which stubs WP functions via Brain Monkey).

**Fix:** make the test extend `rtCamp\Theme\Elementary\Tests\Unit\UnitTestCase`. If the class genuinely needs WordPress, write an integration test instead (extend `Tests\TestCase`).

### `WP_HTML_Tag_Processor not available outside WP integration`

**Cause:** Block-extension unit tests need WordPress's HTML processor, which isn't loaded by the unit suite.

**Fix:** the test should `markTestSkipped()` itself when the class is unavailable. Move the behavioural assertions to the integration suite (`tests/php/Integration/Modules/...`).

```php
protected function setUp(): void {
    parent::setUp();
    if ( ! class_exists( 'WP_HTML_Tag_Processor' ) ) {
        $this->markTestSkipped( 'Needs WP_HTML_Tag_Processor.' );
    }
}
```

### Unit test passes locally, fails in CI

Common causes:

1. **OS case-sensitivity.** Linux is case-sensitive; macOS often isn't. `class Foo` in `foo.php` works on Mac, breaks on Linux. Rename to match.
2. **Composer dev deps not installed.** CI may skip dev requirements; check the install step.
3. **PHP version mismatch.** The theme requires PHP ≥ 8.2. Ensure CI uses the same.

### Integration test can't find the test WordPress install

**Cause:** `tests/bootstrap.php` couldn't locate `wordpress-tests-lib`.

**Fix:** set one of:

```bash
export WP_TESTS_DIR=/path/to/wordpress-tests-lib
```

```bash
npm run wp-env:start
# wp-env exposes WP_TESTS_DIR automatically
```

---

## PHPStan errors

### `Parameter #1 $X of function register_post_type expects lowercase-string&non-empty-string, string given.`

**Cause:** PHPStan doesn't know your `get_slug()` returns a lowercase non-empty string.

**Fix:** annotate the abstract method (already done in `AbstractPostType`):

```php
/**
 * @return non-empty-string&lowercase-string
 */
abstract public function get_slug(): string;
```

If you're seeing this on your own slug method, copy the annotation.

### `Trait X is used zero times and is not analysed.`

**Cause:** PHPStan refuses to analyse traits unless something uses them.

**Fix:** the framework's `ContainerAwareTrait` has an `ignoreErrors` entry in `phpstan.neon.dist` for exactly this. For any other "trait used zero times" warning, either:

- Use the trait somewhere, or
- Delete the unused trait, or
- Add an ignoreErrors entry (last resort).

### `Template type T of method X::get() is not referenced in a parameter.`

**Cause:** You added a `@template T` to a method whose only use of `T` is the return type. PHPStan strict says template params must appear in parameter lists.

**Fix:** drop the `@template` and use `mixed` as the return type, or restructure the method so `T` appears as a parameter type.

---

## phpcs noise

These are **style** errors, not functional failures. They block CI but never break runtime.

### `Missing doc comment for class X`

**Fix:** add a one-line docblock above the class:

```php
/**
 * Short summary of the class.
 */
class X { /* ... */ }
```

### `All output should be run through an escaping function …`

**Cause:** The WordPress sniff is overly aggressive about `sprintf()` output that goes into RuntimeException or similar internal uses.

**Fix:** if the value is genuinely internal (never echoed to the page), wrap the offending line with phpcs:ignore:

```php
throw new ContainerException( sprintf( 'Service "%s" not found.', $id ) ); // phpcs:ignore WordPress.Security.EscapeOutput
```

Better long-term: add an `<exclude-pattern>inc/Framework/</exclude-pattern>` block to `phpcs.xml.dist` for the `WordPress.Security.EscapeOutput` rule, since framework code never echoes.

### `It is recommended not to use reserved keyword "X" as function parameter name`

PHP allows it; phpcs warns. Either rename the parameter (e.g. `$callable` → `$callback`), or accept the warning.

---

## Build / asset errors

### Webpack rebuilds aren't picked up

**Cause:** The asset version cached by the browser, or the `.asset.php` manifest wasn't regenerated.

**Fix:**

1. Hard-reload (`Cmd+Shift+R` / `Ctrl+Shift+R`) to bypass browser cache.
2. Confirm `assets/build/<file>.asset.php` was updated.
3. Restart `npm run start` if you're in watch mode.

### Script enqueues but 404s

**Cause:** `$this->build_uri` doesn't match `$this->build_dir`. Common when the site is moved or `WP_HOME` changes.

**Fix:** in `inc/Providers/CoreServiceProvider.php`, confirm the factory uses `ELEMENTARY_THEME_BUILD_URI` (which is computed from `get_template_directory_uri()`), not a hardcoded URL.

---

## Catch-all: how to ask for help

If your problem isn't here:

1. **Reproduce the error in isolation.** Drop unrelated code until you have the smallest case.
2. **Capture the full stack trace.** Don't paraphrase; copy verbatim.
3. **Check `do_action('elementary_theme_kernel_booted', …)` fired.** If not, the kernel never finished booting and the symptom is downstream of a different bug.
4. **Compare to a working module.** The reference implementations under `inc/Modules/BlockExtensions/` are battle-tested. Diff against them.

---

## See also

- The architecture being troubleshot → [Architecture Overview](02-architecture-overview.md)
- Conventions whose violation triggers many of these errors → [Conventions](10-conventions.md)
- Testing setup details → [Testing](08-testing.md)
