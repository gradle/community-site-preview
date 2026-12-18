# Traits and extensions

With traits and extensions, schemas that their authors publish apart compose with each other.
[Declarative Gradle plugins](../../gradle/plugins/index.md#what-a-plugin-is) use them to work together.
Every body of a [root](../basics/index.md#roots), a [record](../types/index.md#records) or an extension accepts extensions, unless its declaration is [closed](#closed).
To write configurations, read [Activation](#activation).
The other sections are for the authors of schemas and of Gradle plugins.
To try a pair of this page in the [playground](../../playground/), click *Open in playground* under the pair.
The two pairs that require a second schema have no such link.

For the same pattern in the schema of a Gradle plugin, see [Write declarative plugins](../../gradle/plugins/index.md).
That schema has a trait, and an extension for it with the block name `linting`.
Its root carries this trait and a trait of the [bootstrap schema](../../gradle/builds/index.md#settings-structure).

## Traits { #traits }

A *trait* is a named label that a root, a record or an extension carries, a little like an interface in Java or Kotlin.
With a trait, an extension targets a family of bodies at once, instead of naming each body.

In this pair, `JavaLibrary` and `JavaApplication` carry the trait `JavaComponent`:

```xdls title="java.xdls"
trait JavaComponent {
  javaVersion: Int
}

root JavaLibrary with JavaComponent {
  javaLib {}
}

root JavaApplication with JavaComponent {
  javaApp {
    mainClassName: String
  }
}
```

```xdl title="app.xdl"
javaApp {
  mainClassName "my.App"
  javaVersion 17
}
```

[Open in playground](../../playground/#p1.fY8xCgJBDEWnnlOEPYBgJWwnWyliI9hHGTSykxkyYWVZ9l4ez6iNU2gX_n_vQ5xzDxUkhS0O2KWYEwdWmDzAzZJjkEKJW9iw-tl7SemD7ugkKCPcSa8_XENgmitrnXNPZ1Sb_Gca9r4BIhJ3PZayxxhaOKgQX6x5zX6TFQdNHBfWNPUTsFyZ9QQ.bGFuZ3VhZ2UvZXh0ZW5zaW9ucy8jdHJhaXRz)

- A trait declares properties, as `JavaComponent` declares `javaVersion`, or has no body.
- A trait with no body, such as `trait HotReloadable`, is a *marker*.
  The bodies that carry it and are not closed accept the extensions that target it.
- A root, a record or an extension carries traits with a `with` clause, joined with `&`, as in `root WebApp with JavaComponent & HotReloadable`.
- A body that carries a trait has the properties of the trait, as if it declared them.
  You assign them in the body, as `javaVersion 17` in `javaApp`.
- A body that carries a trait and is not closed accepts the extensions that [target](#targets) the trait.
- The [head](../defaults/index.md#heads) of a [defaults rule](../defaults/index.md#rules) can name a trait, and the rule then matches every body that carries the trait.
- A trait declaration has no `with` clause.
- A body cannot declare a property that one of its traits declares.
- A trait is not a type, so no property has a trait as its type.
- A `with` clause names only traits.

For the last three rules, the schema errors are these, in the same order:

```text title="Diagnostics"
property 'name' declared in both root 'T' and trait 'X'
'Foo' is a trait and cannot be used as a property type
'NotATrait' is not a trait
```

## Extensions { #extensions }

An *extension* is an optional block that a schema declares for a set of bodies, often bodies of other schemas.
Like a root, an extension has a [declared name and a block name](../basics/index.md#roots), such as `HotReloadExtension` and `hotReload`.

In addition to the declarations of the pair above, this schema declares a marker trait, a third root and two extensions:

```xdls title="traits-extensions.xdls"
trait JavaComponent {
  javaVersion: Int
}

trait HotReloadable

root JavaLibrary with JavaComponent {
  javaLib {}
}

root JavaApplication with JavaComponent {
  javaApp {
    mainClassName: String
  }
}

root WebApp with JavaComponent & HotReloadable {
  webApp {
    port: Int = 8080
  }
}

extension Dependencies for JavaComponent {
  dependencies {
    api: [DependencyNotation]?
    implementation: [DependencyNotation]?
  }
}

extension HotReloadExtension for JavaComponent & HotReloadable {
  hotReload {
    /// How long to wait after a change has been detected
    /// before the component is hot-reloaded?
    reloadDelayMs: Int = 0
  }
}

/// Simplified dependency notation.
type DependencyNotation = String | Symbol
```

```xdl title="web-app.xdl" hl_lines="3-6"
webApp {
  javaVersion 17
  hotReload {
    // wait 200ms before reloading to debounce changes
    reloadDelayMs 200
  }
}
```

[Open in playground](../../playground/#p1.fVJBTsMwEEQc_Yo9cYMWLlSVEEItEiDogUpwQBycZNsYObZlL4So9KH8BjtO0kJTbsl6ZnZm7IODw2-yXBDc8Q8-0YXRChXBigG8-ckTWie0GsOtIrZmLGJvND2i1DzjiUTGrNaRfy8Sy20FpaB8j6CHwGodpDrWlTFSpJz8nv-YHlZ_AxRcqInkzs14gWOYkxVq6U82ss-YBHiP2tFv87ViGdFR3GhLdVy4gNFwNGx18ZNQhS5gigZVhioV6GChbY_fbBsSdbkRY3jpuNVMUx359bI-FoWRWHh-PdyP_OOlC3PdjXYd9WXO20ljbzAYeFQJUqslkIYy3DNfEFrgkOZcLRFy7iBBVD4eYUqYdcwE_VYEyhHSbq1wYcuxrddgFnPGvylKXj24tueu5KA1D1WIhcBsU2MFqinhhFFlEHbb8TLxIcAXzKsi0ZJt3evWW4bT8978MfLZcFi4Nk80K2IjGSb6XaXYtOF24wRyk-QH.bGFuZ3VhZ2UvZXh0ZW5zaW9ucy8jZXh0ZW5zaW9ucw)

- Every extension has a `for` clause, which names the [targets](#targets) of the extension.
- With `extension Dependencies for JavaComponent`, every body that carries `JavaComponent` and is not closed accepts a `dependencies { … }` block.
- The body of an extension is one block, named by its block name, as the body of a root is.
- In a configuration, you activate the extension with its block name, such as `hotReload`.
  In the head of a defaults rule or a preset, you can write either name.
  A `for` clause names an extension by its declared name, such as `HotReloadExtension`.
- The properties of an extension are [required, defaulted or optional](../basics/index.md#required-defaulted-optional), as in a root.
  In the pair, `reloadDelayMs` is defaulted, and the properties of `dependencies` are optional.

### Activation { #activation }

An extension is *inactive* in a body until you activate it there.
You *activate* it when you write its block name with a block, in a body that accepts the extension.
The block has the form of a record value.

In `web-app.xdl` above, you activate `HotReloadExtension` with the highlighted block.
Only `webApp` accepts it, because the extension targets `JavaComponent & HotReloadable`, and only `WebApp` carries both traits.

An extension is active in a body in each of these cases:

- You write its block in the body.
  The block can be empty.
  With `hotReload { }`, `reloadDelayMs` has its [schema default](../basics/index.md#required-defaulted-optional), `0`.
- The body of a [defaults rule](../defaults/index.md#deep-merge) contains the block, as in the rule `webApp { hotReload { reloadDelayMs 100 } }`.
- You invoke a [preset](../defaults/index.md#invoke-preset) of the extension in the place of its block.

Activation has these rules:

- A defaults rule whose head names the extension, such as `hotReload { reloadDelayMs 100 }`, never counts as an activation.
  Its values are defaults for the bodies where the extension is active.
- Extensions are optional.
  A [definition](../basics/index.md#roots) with no `dependencies` or `hotReload` block is complete.
  Each extension then stays inactive, unless you invoke a preset of it, or a matching defaults rule contains its block.
- You activate an extension only with a block.
  `dependencies 3` is an error.
- You activate an extension at most once in a body.
  A second `hotReload { … }` block in `webApp` is an error.
- You activate an extension only in a body that accepts it.
  `hotReload { }` in `javaLib { }` is an error, because `JavaLibrary` does not carry `HotReloadable`.

For the last three rules, the evaluator reports these errors, in the same order:

```text title="Diagnostics"
extension 'dependencies' must be activated with a '{ ... }' block
extension 'hotReload' is activated more than once
unknown property 'hotReload'; extension 'HotReloadExtension' requires trait 'HotReloadable', but root 'JavaLibrary' does not declare it
```

## Targets of an extension { #targets }

The `for` clause names the *targets* of an extension, joined with `&`.
The `for` clause names each target by its declared name, such as `for JavaLibrary`, and never by its block name.

In this pair, `Migrate` targets two traits, and `Repository` carries both:

```xdls title="repository.xdls"
trait Persistent

trait Versioned

root Repository with Persistent & Versioned {
  repo {
    storage: String
    schemaVersion: Int
  }
}

extension Migrate for Persistent & Versioned {
  migrate {
    from: Int
    to: Int
  }
}
```

```xdl title="repo.xdl"
repo {
  storage "/var/data"
  schemaVersion 3
  migrate {
    from 2
    to 3
  }
}
```

[Open in playground](../../playground/#p1.fY69CsJAEIRT71MMKWwD2uUNLARRsD_MJrkiWdlb_EHyvL6G-Tk1iNgtszPfTJIkD1PnDVvW4INxa0STchgUabkgUhHDjk8SvInecPFWzxJYfMy4E6C9dTyA0AdcxTn2pr6tJu1Yc-NiJMe67wQ66oj42vMGFRtfqTNGKfqvqYm2qaxUaV48wGTOfm-Ki5BmZ6dZ4cyl9LUJq59oLCN3_A_QJw.bGFuZ3VhZ2UvZXh0ZW5zaW9ucy8jdGFyZ2V0cw)

A target is one of four kinds of declaration:

| Target | The bodies that accept the extension |
| --- | --- |
| A trait | Every body that carries the trait and is not closed. |
| A root | The body of the root. |
| A record | Every value of the record, at any depth, as a property value, a list element, a map value or a [union](../types/index.md#unions) branch. |
| An extension | The block of the extension, wherever it is active. |

In a schema, `&` has three readings, by where it stands:

| Where `&` stands | Example | Reading |
| --- | --- | --- |
| Between the traits of a `with` clause | `root Repository with Persistent & Versioned` | The body carries each trait. |
| Between the traits of a `for` clause | `for Persistent & Versioned` | The traits are constraints. A body accepts the extension when it carries every trait. |
| Between the named targets of a `for` clause | `for Dependencies & Snapshots` | The named targets are alternatives. The block of each accepts the extension. |

These rules apply to the targets:

- When a `for` clause names bodies and traits, the traits are constraints on each named body.
  For example, with `for JavaLibrary & HotReloadable`, `JavaLibrary` accepts the extension only when it carries `HotReloadable`.
- In the head of a [defaults rule](../defaults/index.md#heads), `&` joins traits, and the rule matches every body that carries each trait.
- With a named target, such as `for Library`, only that declaration accepts the extension.
  The author of that declaration has only to declare its body without the `closed` modifier.
- With a trait target, such as `for CatalogEntry`, every body that carries the trait and is not closed accepts the extension, also in schemas written later.
  With a trait, the bodies of an ecosystem accept extensions that their authors cannot list.
- A [type alias](../types/index.md#type-aliases) is never a target, even an alias of a record.
  Name the declaration that the alias stands for.
- A `for` clause can name any body that is not closed, including the body of its extension, as in `extension E for E`.
  You write the nesting in a configuration one block at a time, so it is always finite.
- A `for` clause is a schema error when one of its names is unknown or [ambiguous](../packages/index.md#name-resolution), or names a closed declaration or a type alias.

For `extension E for MyAlias`, where `MyAlias` is a type alias, the schema has this error:

```text title="Diagnostics"
'MyAlias' is a type alias and cannot be an extension target
```

## Nested extensibility { #nested-extensibility }

The block of an extension can stand at any depth of a definition.
It can be in the block of a root, in each value of a record, or in the block of another extension.

Every root, record and extension body accepts extensions, unless its declaration is closed.
As the author of a schema, you choose the bodies that accept no extension, with the [`closed` modifier](#closed).

Root, record and extension declarations have their clauses in one order:

1. the declared name;
2. the optional `with` clause, which names the traits of the body;
3. for an extension only, the `for` clause, which names its targets.

```xdls title="declaration-forms.xdls"
trait Named {
  name: String
}

root Project with Named {
  project {
    modules: [Module]
  }
}

record Module with Named {
  path: String
}

extension Docs with Named for Project {
  docs {
    format: String = "html"
  }
}
```

```xdl title="declaration-forms.xdl"
project {
  name "shop"
  modules [
    { name "api" path "api" },
  ]
  docs {
    name "Shop manual"
  }
}
```

[Open in playground](../../playground/#p1.ZU9BCoMwEPTsKwbPfYHQW68tBY_iIWhaU0xW4koL4mv7kSYxlZTehpnZmdksy95shWJchJYdlhwwDpWo2Cpzz9c8t0SMq6WHbBlPxX3iHSPtMaCpmwc5lajPATWOXUOEbMl22Ni_DMF92idfLM2kyOBE7ZS6b2T3If6y8_pW7SQt-BuDI4qe9VDEAelM_x6KqafRq3Ey6pCyRFWMqgi7IlwPTm5-Gzdn5XKghZnFXvYB.bGFuZ3VhZ2UvZXh0ZW5zaW9ucy8jbmVzdGVkLWV4dGVuc2liaWxpdHk)

In `extension Docs with Named for Project`, the two clauses are independent:

- `for Project` names the targets of `Docs`, the bodies where you write the block of `Docs`.
- `with Named` names the traits that the body of `Docs` carries.
  The body of `Docs` has the properties of `Named`, and accepts the extensions that target `Named`.
  In `declaration-forms.xdl`, the `docs` block has a `name`, as the root and each `Module` value have.
- Each clause can join several names with `&`.

### Extend a record { #extend-record }

When an extension targets a record, every value of the record accepts the block of the extension.
The value can be a property value, a list element, a map value or a union branch, at any depth.

For example, a Gradle plugin for audits adds a block for software bill of materials (SBOM) metadata to each library of the [version catalog](../types/index.md#version-catalog).
The schema of the plugin, `audit.xdls`, declares an extension whose target is the `Library` record of the catalog.
With `version-catalog.xdls` and `audit.xdls` in the [validation environment](../basics/index.md#roots), you write `sbom { … }` in a library entry.
This example requires a [host program](../basics/index.md#two-languages) that gives the evaluator both schemas, such as Gradle:

```xdls title="audit.xdls"
/// SBOM metadata contributed by the audit plugin.
extension Sbom for Library {
  sbom {
    license: String?
    sourceUrl: String?
  }
}
```

```xdl title="version-catalog.xdl"
versionCatalog {
  libraries [
    acme1: "com.acme:lib:1.0",
    groovy-core: {
      group "org.codehaus.groovy"
      name "groovy"
      version { ref "groovy" }
      sbom {
        license "Apache-2.0"
        sourceUrl "https://github.com/apache/groovy"
      }
    },
  ]
}
```

The target `Library` is one record.
For a family of records, such as each kind of entry of a catalog, give the records a trait, and target the trait:

```xdls title="version-catalog.xdls (excerpt)"
trait CatalogEntry

record Plugin with CatalogEntry {
  id: String
  version: VersionNotation?
}

record Library with CatalogEntry {
  group: String
  name: String
  version: VersionNotation
}
```

```xdls title="audit.xdls"
/// SBOM metadata contributed by the audit plugin.
extension Sbom for CatalogEntry {
  sbom {
    license: String?
    sourceUrl: String?
  }
}
```

With this schema, each `Plugin` value accepts `sbom { … }` too.

### Extend an extension { #extend-extension }

Unless its declaration is closed, the block of an extension accepts extensions, as the body of a root or a record does.
To extend an extension, name it in the `for` clause, or name a trait of its `with` clause.

For example, a Gradle plugin for snapshot repositories adds a `snapshots` block to the `dependencies` block of [Extensions](#extensions).
The schema of the plugin, `snapshots.xdls`, declares an extension whose target is the extension `Dependencies`.
With `traits-extensions.xdls` and `snapshots.xdls` in the validation environment, you write `snapshots { … }` in `dependencies { … }`.
This example requires a host program that gives the evaluator both schemas, such as Gradle:

```xdls title="snapshots.xdls"
extension Snapshots for Dependencies {
  snapshots {
    repo: String
  }
}
```

```xdl title="library.xdl"
javaLib {
  javaVersion 17
  dependencies {
    implementation [:projects.core]
    snapshots {
      repo "libs-snapshot"
    }
  }
}
```

When several blocks contain artifacts, give their declarations the same trait, and target this trait:

```xdls title="traits-extensions.xdls (excerpt)"
trait HasArtifacts

extension Dependencies with HasArtifacts for JavaComponent {
  dependencies {
    api: [DependencyNotation]?
    implementation: [DependencyNotation]?
  }
}
```

```xdls title="snapshots.xdls"
extension Snapshots for HasArtifacts {
  snapshots {
    repo: String
  }
}
```

The body of `Dependencies` carries `HasArtifacts`, so it accepts `Snapshots`.

### Block names in one body { #block-names }

In one body, each name that you write stands for one property or one extension.
These rules are for the block names of the extensions that a body accepts:

- The block name of an extension that a body accepts differs from each property name of the body, the properties of its traits included.
  Otherwise, the schema has an error.
  For example, `extension Level for JavaComponent { javaVersion { … } }` is an error, because `javaVersion` is a property of `JavaComponent`.
- When a body accepts two extensions with one block name, the schema has a warning.
  For example, `extension Audit for JavaComponent` and `extension LegacyAudit for JavaComponent` can both have the block name `audit`.
  In the bodies that carry `JavaComponent`, neither extension is valid, and `audit { … }` is an error.
- The check is for each body, not for the whole schema, so one block name can stand for two extensions in two bodies.
- These rules apply in every body that accepts extensions: the block of a root, a record value, or the block of an extension.
- In [structural inference](../types/index.md#structural-inference), a record branch accepts the names of its properties and the block names of the extensions that the record accepts.
  For example, in `version-catalog.xdl` of [Extend a record](#extend-record), the evaluator selects the `Library` branch for the value of `groovy-core`, although `Library` declares no `sbom` property.

## Closed bodies { #closed }

With the `closed` modifier, you declare that a body accepts no extension.
Write it before `root`, `record`, `trait` or `extension`, after the [doc comment](../basics/index.md#comments) of the declaration.

```xdls title="manifest.xdls"
trait Auditable

/// The build's root manifest; its shape is fixed.
closed root Manifest with Auditable {
  manifest {
    name: String
  }
}

extension Notes for Auditable {
  notes {
    text: String
  }
}
```

```xdl title="manifest.xdl"
manifest {
  name "app"
  notes {
    text "Draft"
  }
}
```

[Open in playground](../../playground/#p1.bY0xDoJAFESp_ykm29hJr5WJrTZ6gcX9yE9wl-x-Ionhjh5JBKKRWM5k5r0sy54arSh2rRO1Rc1EeZ7jXDGKVmq3SoghKG7WS8lJtxBNSJVtGJJQSsduTZc6JHbT8jAvcRetvlw8CB_KGABvb7zBSaP461D01BNxp-yTBI9jUB4MIS4gfuwngg7zBeHH8TbA2KYxf44w-2hLNfPxBQ.bGFuZ3VhZ2UvZXh0ZW5zaW9ucy8jY2xvc2Vk)

The evaluator rejects `notes { … }` in `manifest.xdl`, although `Manifest` carries the trait that `Notes` targets:

```text title="Diagnostics"
unknown property 'notes'; extension 'Notes' cannot be activated on closed root 'Manifest'
```

- A closed body accepts no extension, by name or through a trait that it carries.
- The schema has no warning for `Notes`, which no body accepts.
  It has none either for an extension whose trait no body carries.
- A `for` clause that names a closed root, record or extension is a schema error.
- A `for` clause that names a closed trait is a schema error too.
  When you close a trait, you do not close the bodies that carry it.
- `closed` has no other effect.
  A closed body still carries the traits of its `with` clause, and has their properties.
  A [defaults rule](../defaults/index.md#heads) whose head names one of these traits still matches the closed body.
- `closed` applies to one body, not to the bodies inside it.
  When you close a root, you do not close the records of its properties.
  Whether a record is closed depends only on its declaration.
- When you close a declaration that another schema names in a `for` clause, that clause is a schema error, not an error in a configuration.

For `extension Notes for Manifest`, and for `extension Notes for Auditable` when `Auditable` is a closed trait, the schema errors are these:

```text title="Diagnostics"
'Manifest' is closed and cannot be extended
'Auditable' is closed and cannot be an extension target
```
