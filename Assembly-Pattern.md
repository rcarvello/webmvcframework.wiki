# The Assembly Pattern

*Architectural concept — WebMVC Framework*

## 1. Overview

The **Assembly Pattern** is the organizing principle by which WebMVC Framework groups every artifact belonging to a single logical feature — controller, model, view, template, language resources, client-side assets, and more — into one cohesive, addressable unit, without requiring any explicit wiring code.

An Assembly is identified by exactly one **identity key**: the pair `(namespace, name)`. Every file that participates in that Assembly is located by the framework purely through a path convention built from that key — never through configuration files, dependency injection containers, or manual `require`/`include` statements.

In short: **the naming convention is not cosmetic — it is the binding mechanism.** The framework's router and loader resolve an incoming request to a namespace/name pair, and from that pair alone are able to locate and assemble every resource the feature needs.

## 2. Motivation

Traditional layered architectures organize code *by technical layer first* (all controllers together, all models together, all views together). This makes a single logical feature — e.g. "Product" — scattered across many top-level folders, discoverable only by knowing (or grepping for) its name in each one.

The Assembly Pattern keeps the layer-first folder structure (for consistency with the rest of the framework's routing and autoloading conventions) but makes the **name** the true unit of cohesion. A developer — or a tool — that knows `(store, Product)` can deterministically enumerate every artifact that belongs to that feature, across every layer, without inspecting any code.

This gives the framework three properties for free:
- **Discoverability** — any artifact belonging to an Assembly can be found by pattern alone.
- **Composability** — the framework can auto-bind Model + Controller + View + Template (and more) at runtime with zero configuration.
- **Tooling leverage** — because the shape of an Assembly is a known, enumerable schema, tools can generate, export, package, or delete a whole feature mechanically (see §8).

## 3. Core Definition

> An **Assembly** is the set of all resource-layer artifacts, across all resource types, whose file path matches the convention `{resource_type}/{...resource_subpath}/{namespace}/{Name}{extension}` for a given `(namespace, Name)` pair.

Two things follow directly from this definition:

1. **The set is open, not fixed.** An Assembly is not hard-coded as "Model + Controller + View + Template" (a closed quadruple). It is any artifact — present or future, core or optional — that follows the naming convention for that `(namespace, Name)`. Adding a new resource type to the framework (e.g. `events/`, `cache/`) automatically extends what an Assembly *can* contain, with no change to the pattern itself.
2. **Absence is not an error.** Because binding is convention-based rather than declaration-based, an Assembly does not need every possible slot to be valid. If `locales/it-it/store/Product.txt` does not exist, the framework simply does not load it — the Assembly is still well-formed with a smaller footprint.

## 4. Anatomy of an Assembly

### 4.1 Identity: Namespace + Name

- **Namespace** — a directory-like grouping (e.g. `store`, `ai`, `examples/db`) that scopes a set of related Assemblies. It maps 1:1 to a subdirectory shared by every resource type.
- **Name** — the PascalCase identifier of the feature itself (e.g. `Product`, `ListaProdotti`). It maps to the filename (or, for templates, to a lower/snake-case variant, e.g. `Product` → `product.html.tpl`) inside the namespace directory.

Together, `(namespace, Name)` is the sole coordinate the framework needs to resolve, load, and bind the entire Assembly.

### 4.2 Slots

Each resource type an Assembly can draw from is called a **slot**. Slots are divided into **core** (what most people mean when they informally say "MVC") and **optional** (everything else that can attach to the same identity).

| Slot | Path convention | Category |
|---|---|---|
| Controller | `controllers/{namespace}/{Name}.php` | Core |
| Model | `models/{namespace}/{Name}.php` | Core |
| View | `views/{namespace}/{Name}.php` | Core |
| Template | `templates/{namespace}/{name}.html.tpl` | Core |
| Locale (view, EN) | `locales/en/{namespace}/{Name}.txt` | Optional |
| Locale (view, IT) | `locales/it-it/{namespace}/{Name}.txt` | Optional |
| Locale (controller, EN) | `locales/en/controllers/{namespace}/{Name}.txt` | Optional |
| Locale (controller, IT) | `locales/it-it/controllers/{namespace}/{Name}.txt` | Optional |
| Class / helper | `classes/{namespace}/{Name}.php` | Optional |
| Client-side script | `js/{namespace}/{Name}.js` | Optional |
| Stylesheet | `css/{namespace}/{Name}.css` | Optional |
| Images | `imgs/{namespace}/{Name}/...` | Optional |
| SQL (schema / seed) | `sql/{namespace}/{Name}.sql` | Optional |

This table is not exhaustive by design — it is the current, enumerable schema, and is expected to grow as the framework grows (see §8.3).

**Core vs. optional** is a practical distinction, not a structural one from the framework's point of view: nothing in the resolution mechanism privileges controller/model/view/template over any other slot. The distinction matters mainly for tooling — e.g. scaffolding a minimal Assembly vs. a fully-resourced one (`--full` flag, see §8.2).

## 5. Path Resolution Rule

Every slot follows the same generalized template:

```
{resource_root}/{optional_resource_subpath}/{namespace}/{Name}{slot_extension}
```

Where:
- `resource_root` is fixed per slot type (`controllers`, `models`, `views`, `templates`, `locales/en`, `js`, …).
- `namespace` may itself be a multi-level path (e.g. `examples/db`), which the framework treats as a single opaque identity component — this is why tooling around Assemblies (export, scaffolding) must preserve nested namespaces rather than flattening them.
- `Name` is case-sensitive for PHP classes (PascalCase, matching PHP class-naming/autoload expectations) and may be transformed (e.g. lower-cased) for non-PHP slots such as templates, per that slot's own convention.

## 6. Runtime Resolution

At request time, the framework:

1. Maps the incoming route to a `(namespace, Name)` pair (via the snake_case/PascalCase URL convention already in place elsewhere in the framework).
2. Resolves the **Controller** slot first, since it is the entry point of execution.
3. As the controller executes, it references its **Model**, **View**, and **Template** by the same identity — the framework does not need these to be explicitly `use`-d or registered, because their location is fully determined by `(namespace, Name)`.
4. Optional slots (locales, classes, js/css, sql) are loaded on demand by the relevant subsystem (i18n resolver, asset pipeline, ORM bootstrap) using the same path convention, and are simply skipped if absent.

No Assembly is ever "registered" anywhere — its existence is entirely inferred from the filesystem matching the convention. This is what makes the pattern zero-configuration.

## 7. Relationship to Established Patterns

The Assembly Pattern is not a single textbook pattern but a deliberate combination of ideas from several:

- **Convention over Configuration** (Ruby on Rails lineage) — but applied *across multiple layers simultaneously* under one shared key, rather than to a single layer (e.g. table→model naming).
- **Vertical Slice / Feature-Oriented Architecture** — the true unit of organization is the feature (`Product`), not the technical layer, even though the physical folder structure remains layer-first for consistency with routing/autoloading.
- **Page Controller pattern** — extended to bundle the view and template as first-class members of the same unit, rather than the controller alone.
- **Open/Closed resource schema** — similar in spirit to plugin/extension architectures, where new "slot types" can be introduced without modifying the resolution mechanism itself.

What distinguishes the Assembly Pattern from any one of these individually is that the binding key is shared across an *open-ended* set of resource types, not a fixed set of layers.

## 8. Tooling Around Assemblies

Because an Assembly's shape is a known, enumerable schema (§4.2), it becomes possible to build tooling that operates on whole Assemblies mechanically, rather than on individual files.

### 8.1 `export-namespace` (partially developed)

Given a namespace, walks every known slot's `{resource_root}/{namespace}` directory and copies (or deletes, in `--clean` mode) everything found, into a distributable `exports/` tree with the same structure. Since it iterates over *namespaces* rather than individual Assembly names, it operates one level above a single Assembly — it exports every Assembly living in that namespace at once.

### 8.2 `make:assembly` (planned)

```
php climvc make:assembly store Product [flags]
```

Scaffolds a new Assembly by generating stub files for some or all slots at once, using the same schema as `export-namespace`. Anticipated flags:

- `--only=controller,model` — generate a subset of slots.
- `--skip=locales` — generate everything except named slots.
- `--full` — generate all slots, including optional ones, vs. core-only by default.
- `--force` — allow overwriting existing files (refused by default).
- `--dry-run` — preview the file list without writing anything.

### 8.3 A Shared Schema as Source of Truth

Both tools ultimately need the same information: the list of slots, their path templates, and whether each is core or optional. Rather than duplicating this list in each tool, it is intended to live in one shared schema (e.g. a PHP config array of `{slot_name => [path_template, category]}`), so that adding a new slot to the framework (e.g. `events/{namespace}/{Name}.php`) is a one-line change that both export and scaffolding tooling pick up automatically.

## 9. Worked Example: the `Product` Assembly

Namespace: `store` — Name: `Product`

```
controllers/store/Product.php
models/store/Product.php
views/store/Product.php
templates/store/product.html.tpl
locales/en/store/Product.txt
locales/it-it/store/Product.txt
locales/en/controllers/store/Product.txt
locales/it-it/controllers/store/Product.txt
classes/store/Product.php
js/store/Product.js
css/store/Product.css
imgs/store/Product/
sql/store/Product.sql
```

All thirteen paths share nothing but the pair `(store, Product)`. The framework needs no manifest, no service registration, and no explicit `include` to treat them as one unit — the convention itself is the assembly mechanism.

## 10. Design Principles Recap

- **Identity is the key, not the layer.** `(namespace, Name)` — not "which folder is it in" — is what defines an Assembly.
- **The schema is open and enumerable.** Slots can be added without changing the pattern; tooling can enumerate slots without inspecting code.
- **Absence is normal, not an error.** An Assembly is valid with only its core slots populated; optional slots attach opportunistically.
- **Convention is the binding mechanism, not a style guide.** The framework's resolver *depends on* the naming convention to function — it is not merely a readability aid.
