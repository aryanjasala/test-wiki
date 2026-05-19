# Elementary Theme — Developer Documentation

Welcome. This is the canonical reference for the **Elementary** WordPress theme and the framework layer it ships with (`inc/Framework/`).

The docs are written for two audiences:

- **Junior developers** new to the codebase — start at [Getting Started](01-getting-started.md) and work through in order.
- **AI coding agents** — see [AI Agent Notes](14-ai-agent-notes.md) first; it tells you which file to touch for which kind of change.

Everything here describes the **post-refactor architecture**: PHP-DI container, service providers, auto-discovered modules, abstract base classes, and a two-tier test strategy (Brain Monkey unit + WP integration).

---

## Table of contents

| # | Doc | What it covers |
|---|-----|----------------|
| 1 | [Getting Started](01-getting-started.md) | Install, run tests, build your first module |
| 2 | [Architecture Overview](02-architecture-overview.md) | Layers, boot sequence, request lifecycle |
| 3 | [Dependency Injection](03-dependency-injection.md) | The container, autowiring, factories, scopes |
| 4 | [Service Providers](04-service-providers.md) | When and how to write a provider |
| 5 | [Modules & Auto-Discovery](05-modules-and-discovery.md) | The `ModuleInterface`, the loader, `load_order` |
| 6 | [Abstracts Reference](06-abstracts.md) | `AbstractPostType`, `AbstractTaxonomy`, `AbstractBlockExtension`, `AbstractRestController`, `AbstractShortcode` |
| 7 | [Traits Catalogue](07-traits.md) | `AssetLoaderTrait`, `ContainerAwareTrait`, `Singleton` (legacy), `AutoloaderTrait` |
| 8 | [Testing](08-testing.md) | Unit vs integration, Brain Monkey, fixtures, mocking via DI |
| 9 | [Recipes](09-recipes.md) | Copy-paste solutions for the 10 most common tasks |
| 10 | [Conventions](10-conventions.md) | Style, naming, file organisation, namespacing |
| 11 | [Troubleshooting](11-troubleshooting.md) | Common errors and fixes |
| 12 | [Migration Guide](12-migration-guide.md) | Move legacy singleton code onto DI |
| 13 | [Glossary](13-glossary.md) | Terms used across these docs |
| 14 | [AI Agent Notes](14-ai-agent-notes.md) | Operating manual for AI coders |
| – | [Asset Build Process](asset-building-process.md) | Webpack pipeline (pre-refactor doc, still current) |

---

## Quick links

- **Add a new custom post type** → [Recipes § CPT](09-recipes.md#add-a-custom-post-type)
- **Add a new block extension** → [Recipes § Block Extension](09-recipes.md#add-a-block-extension)
- **Replace a service in a test** → [Testing § Mocking via DI](08-testing.md#mocking-via-the-container)
- **Wire a new service that needs config** → [Service Providers § Writing a provider](04-service-providers.md#writing-a-provider)
- **Lint / type-check / test commands** → [Getting Started § Commands](01-getting-started.md#commands)

---

## Top of mind

Three rules. Internalise these before writing code.

1. **No new singletons.** The `Singleton` trait exists for one class (`Main`). Every new service belongs in the container.
2. **Auto-discovered modules implement `ModuleInterface`**. Explicit services bind via `ServiceProvider`. Don't mix the two.
3. **Constructor-inject, don't service-locate.** Services should declare their dependencies in `__construct(...)`. Only reach for `Container::get()` at the top of the call graph (kernel, providers).

If a change you're making seems to require breaking one of these rules, treat that as a signal to re-read the relevant doc before continuing.
