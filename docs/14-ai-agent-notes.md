# 14. AI Agent Notes

**Audience: AI coding agents (Claude, GPT, Copilot, Cursor, etc.) and the humans who orchestrate them.**

This page is the operating manual for getting an AI agent to make correct changes inside this codebase without exhaustively re-reading the rest of the docs. It compresses the architecture's "load-bearing" rules so they can be quoted verbatim into a system prompt or pasted into an agent's context window.

If you're a human reading this for the first time, just read it as a "rules of engagement" summary. Everything below has fuller treatment in the other docs.

---

## TL;DR for the agent

1. **The framework lives in `inc/Framework/`. Treat it as upstream code — don't modify it to fix a theme-level problem.**
2. **All new theme features go under `inc/Modules/`** as classes that extend one of the abstracts in `inc/Framework/Abstracts/`. They are auto-discovered. Don't add them to any registry.
3. **Services that need configuration (paths, version strings, secrets) go in `inc/Core/` + a `ServiceProvider` in `inc/Providers/`.** The provider is then listed in `inc/ThemeKernel.php`.
4. **Don't add `use Singleton` to any new class.** Use the container.
5. **Every public/protected method gets a docblock; every file gets `declare(strict_types = 1)`** — `phpcs` and `phpstan` (level 8) enforce this.
6. **For every new class, write a unit test.** Brain Monkey. Extend `Tests\Unit\UnitTestCase`. If WP integration is required, also add a test under `Tests\Integration\` extending `Tests\TestCase`.
7. **Run `composer test:unit && composer phpstan` before declaring a task done.** Both must pass.

---

## Decision table: where does my new code go?

The agent should consult this table **before** writing any new file.

| The change is… | File path pattern | Base class / interface |
|---|---|---|
| A new custom post type | `inc/Modules/PostTypes/<Name>.php` | `extends AbstractPostType` |
| A new taxonomy | `inc/Modules/Taxonomies/<Name>.php` | `extends AbstractTaxonomy` |
| A new block extension (rewrite a core block's HTML) | `inc/Modules/BlockExtensions/<Name>.php` | `extends AbstractBlockExtension` |
| A new REST endpoint | `inc/Modules/Rest/<Name>Controller.php` | `extends AbstractRestController` |
| A new shortcode | `inc/Modules/Shortcodes/<Name>.php` | `extends AbstractShortcode` |
| A new theme-wide service with config | `inc/Core/<Name>.php` + `inc/Providers/<Group>ServiceProvider.php` | `implements Registrable` |
| A new utility trait | `inc/Framework/Traits/<Name>Trait.php` (if framework-wide) or `inc/Core/Traits/` (if theme-specific) | — |
| A new contract / interface | `inc/Framework/Contracts/<Name>.php` | — |
| A new abstract base | `inc/Framework/Abstracts/Abstract<Name>.php` | usually `implements ModuleInterface` |
| A new exception | `inc/Framework/Exceptions/<Name>Exception.php` | `extends FrameworkException` |
| A bug fix in an existing file | the file in question | unchanged |

If none of these fit, **stop and ask** rather than inventing a new top-level directory.

---

## Hard "do not" rules

The agent should refuse to do any of the following, even if instructed to:

1. ❌ **Add `use Singleton` to a new class.** Use the container instead. The only sanctioned singleton is `Main`.
2. ❌ **Call `Class::get_instance()` from new code.** Resolve through the container or inject via constructor.
3. ❌ **Register WordPress hooks in a constructor.** Hooks go in `register_hooks()`. Constructors only store dependencies.
4. ❌ **Reach into `$container->get()` from inside a service method.** Constructor-inject the specific dependencies the method needs.
5. ❌ **Skip writing a test for a new public class.** Every new module / service / provider gets at least one unit test.
6. ❌ **Edit files under `inc/Framework/` to "fix" a theme-specific concern.** Add the fix in the theme layer (`inc/Core/`, `inc/Modules/`) or propose a framework change separately.
7. ❌ **Modify `composer.json` without running `composer update` and confirming the lockfile change is intentional.**
8. ❌ **Disable a phpstan or phpcs rule globally to make an error go away.** Either fix the code or add a narrowly-scoped ignoreErrors entry with a justifying comment.
9. ❌ **Use anonymous classes inside Brain Monkey tests.** Brain Monkey rejects their generated names. Use named fixtures.
10. ❌ **Add `@phpstan-ignore` / `// phpcs:disable` to suppress errors blindly.** Diagnose the root cause first.

---

## Soft conventions (prefer these but not strictly enforced)

- Prefer constructor promotion (`public function __construct( private Foo $foo )`) over manual property declarations.
- Prefer `readonly` for value objects.
- Prefer many small modules over one large one. A class that handles three core blocks should be three classes.
- Prefer explicit type annotations everywhere (params + return + phpdoc generics).
- Prefer English error messages without trailing periods that have variable interpolation; the messages go to logs, not users.

---

## Self-check before reporting "done"

After making a change, run through this list. If any item is unchecked, the task is not done.

```text
[ ] Every new PHP file starts with `declare(strict_types = 1);`
[ ] Every new public/protected class/method/property has a docblock
[ ] No new `use Singleton` was introduced
[ ] No new `Class::get_instance()` calls were introduced
[ ] Every new public class has at least one unit test
[ ] If the new class talks to WordPress hooks/functions in non-trivial ways,
    it also has an integration test
[ ] `composer test:unit` passes
[ ] `composer phpstan` passes with zero errors
[ ] Verified no unused imports remain in any new/edited file
[ ] If a new service provider was added, it was registered in
    `inc/ThemeKernel.php::$providers`
[ ] If a new module path was added, it was registered in
    `inc/ThemeKernel.php::$module_paths`
```

The agent should explicitly state which checks passed when reporting back. "Tests pass" is not enough — say which tests, what count, what was the phpstan exit code.

---

## Anti-patterns to flag, even if not asked

If the agent notices any of these in code adjacent to its task, it should mention them (without unilaterally fixing them — that's scope creep):

- New singletons using `use Singleton`.
- Hook registration happening in constructors instead of `register_hooks()`.
- `$container->get(...)` calls inside service methods.
- Procedural code at the top of a file in `inc/Modules/` or `inc/Core/`.
- Missing docblocks on classes (will fail phpcs).
- Missing `declare(strict_types = 1);`.
- Test files that extend the wrong base class (e.g. `WP_UnitTestCase` for a unit test).

Surface these as observations: "noticed singleton usage in adjacent file `Foo.php`; should we file a follow-up?" The user decides whether to expand scope.

---

## When the agent should stop and ask

These situations should trigger a clarifying question rather than a guess:

1. **Two abstracts could fit.** E.g. a feature that's both a CPT and exposes a REST endpoint. Ask if it should be two separate modules.
2. **No abstract fits.** Ask whether a new abstract should be added (only worth it if 3+ subclasses are expected) or whether `ModuleInterface` should be implemented directly.
3. **A change would touch `inc/Framework/`.** Framework changes are higher-stakes and should be confirmed.
4. **A change requires editing `composer.json` or `phpunit*.xml.dist`.** Configuration changes have downstream effects.
5. **A change affects more than 5 files across the theme.** Mass refactors should be discussed before execution.
6. **The user's instruction conflicts with a "Hard do-not" rule above.** Don't violate it silently; explain the conflict and offer alternatives.

---

## Quoting these docs in agent context

If you're configuring an agent system prompt and want it to follow these rules, the minimum payload is:

1. The Decision Table above.
2. The Hard "do not" rules.
3. The Self-check before "done".

Roughly 1500 tokens. The rest of the docs in this folder are reference material the agent can fetch on demand.

---

## Suggested system prompt fragment

If you're embedding this codebase's conventions into an AI agent's system prompt, a minimal payload would be:

```
You're modifying the rtCamp Elementary WordPress theme. The architecture is:

- `inc/Framework/` is upstream framework code. Don't modify it for theme-specific concerns.
- `inc/Modules/` holds auto-discovered features. New features go there; they extend
  one of `AbstractPostType`, `AbstractTaxonomy`, `AbstractBlockExtension`,
  `AbstractRestController`, or `AbstractShortcode`. No registration step needed.
- `inc/Core/` holds first-class services. They implement `Registrable` and are
  bound by a `ServiceProvider` in `inc/Providers/`, which is listed in
  `inc/ThemeKernel.php`.
- DO NOT use the Singleton pattern (`use Singleton` / `::get_instance()`) in new code.
- DO NOT add WordPress hooks in constructors; put them in `register_hooks()`.
- DO NOT call `$container->get()` from service methods; constructor-inject.
- Every PHP file starts with `declare(strict_types = 1);`.
- Every new public class needs a unit test (Brain Monkey) and, if WP-integrated,
  also an integration test (WP_UnitTestCase).
- Run `composer test:unit && composer phpstan` to verify changes.
- Read docs/14-ai-agent-notes.md for the full operating manual.
```

That ~250 token fragment gets the agent ~80% of the way to producing correct code on the first try.

---

## See also

- The decision table in fuller form → [Architecture Overview § Decision tree](02-architecture-overview.md#decision-table)
- The hard rules with their justifications → [Migration Guide § What not to do](12-migration-guide.md#what-not-to-do), [Conventions](10-conventions.md)
- The self-check tests → [Testing](08-testing.md)
- The "where does my code go" recipe → [Recipes](09-recipes.md)
