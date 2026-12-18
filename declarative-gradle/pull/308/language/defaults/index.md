# Defaults and presets

A [schema default](../basics/index.md#required-defaulted-optional) is one fallback value for one property.
A Gradle build has more sources of defaults, such as its settings file and each of its plugins.
For these sources, XDL has *composable defaults*, which the evaluator composes into the [effective definition](../evaluation/index.md#effective-definition) of a configuration.
They are defaults rules, which the evaluator uses wherever their head matches, and presets, which you invoke by name.
In a [Gradle build](../../gradle/integration/index.md), the [descriptor](../../gradle/plugins/index.md) of a declarative Gradle plugin contains defaults rules and presets.
Gradle orders the rules in [the layers of defaults](../../gradle/builds/index.md#defaults-and-their-layers) of a build.
To invoke a preset in a Gradle project file, see [Presets: defaults invoked by name](../../gradle/builds/index.md#presets).

To try a pair of this page in the [playground](../../playground/), click *Open in playground* under the pair.
The examples with several files require a [host program](../basics/index.md#two-languages) that sets up their layers, so they have no such link.

## Properties for defaults rules and presets { #defaults-presets }

The built-in type `default` is the type of a [defaults rule](#rules), not of a value.
In a schema, you use it only in two property types: `[default]`, a list of rules, and `[String: default]`, a map of presets by name.
In this pair, the [root](../basics/index.md#roots) `Workspace` declares both, and the configuration contains one rule and one preset:

```xdls title="workspace.xdls" hl_lines="15-16"
trait Publishable {
  publishJavadoc: Bool?
}

root Library with Publishable {
  library {
    name: String
    javaVersion: Int = 8
    tags: [String]?
  }
}

root Workspace {
  workspace {
    defaults: [default]?
    presets: [String: default]?
  }
}
```

```xdl title="workspace.xdl"
workspace {
  // ambient defaults rules
  defaults [
    library { javaVersion 17 },
  ]
  // presets, by name
  presets [
    java17Lib: library { javaVersion 17 publishJavadoc true },
  ]
}
```

[Open in playground](../../playground/#p1.dZHBagIxEIb3nKf4H0AQT5ZAEby19FAotAfxMNGoqXEjk9mKlH11MZtdV5fS28z8me-fmRRFcREmJ3ivjHdxR8Zb_Crg2Oav9EPrsNKYh-BnqlaKQxC8OcPEZ5yc7P60-k5sYqCkg9X4EHblNhe-E_LTcnSh1HgpBc94yoLQNmos2qfLWarVveFX4H080qp1OA0yYG03VHlpurswt6ct2EYrd6rGo97gh6jxGHQwzqapbkxw5W1UdxMsMrrf8nEhTKaoR0lftrDOfwRzzodQ_UgdpemdTNM59f_A4VdAuLI3k1pdAQ.bGFuZ3VhZ2UvZGVmYXVsdHMvI2RlZmF1bHRzLXByZXNldHM)

- The value of a `[default]` property is a list of *ambient* defaults rules, which the evaluator uses wherever their head matches.
- The value of a `[String: default]` property is a map of [presets](#presets), which are rules with a name that you invoke by name.
- Only a root declares a `[default]` or a `[String: default]` property, directly or through a [trait](../extensions/index.md#traits) that it carries.
  Such a property in a [record](../types/index.md#records) or an [extension](../extensions/index.md#extensions) is an error.
- `[default]` and `[String: default]` are the only valid uses of `default`.
  Every other use, such as a [union](../types/index.md#unions) branch or a map key, is an error.
- `default` is the name of a built-in type, not a keyword.
- You cannot assign either property in the body of a rule, so there are no defaults of defaults.

For example, a `defaults: [default]?` property in a record `Options` is an error:

```text title="Diagnostics"
'[default]'-typed property 'defaults' is not allowed on record 'Options'; a defaults slot may only be declared on a root (directly or via a trait it carries)
```

## Defaults rules { #rules }

A *defaults rule* is an element of a `[default]` list.
It has a [head](#heads) and a body, as a block of a configuration has.
The head names what the rule matches, and the body contains default values.
The evaluator uses the assignments of the body as defaults for everything that the head matches.

```xdls title="workspace.xdls"
trait Publishable {
  publishJavadoc: Bool?
}

root Library with Publishable {
  library {
    name: String
    javaVersion: Int = 8
    tags: [String]?
  }
}

root Workspace {
  workspace {
    defaults: [default]?
    presets: [String: default]?
  }
}
```

```xdl title="workspace.xdl"
workspace {
  defaults [
    // the `library` root's block name
    library { javaVersion 17 },
    // every definition carrying the `Publishable` trait
    Publishable { publishJavadoc true },
  ]
}
```

Both rules match a plain `library` definition:

```xdl title="library.xdl"
library {
  name "app"
}
```

This example requires a host program that puts `workspace.xdl` in a [layer](#layers), and evaluates `library.xdl` with it.
For example, Gradle puts the rules of the settings file in the `settings` layer.
When a host program puts `workspace.xdl` in a layer named `settings`, the effective definition of `library.xdl` is:

```text title="Effective definition of library.xdl"
library (root Library)
  name: String = "app" (config)
  javaVersion: Int = 17 (settings default for root library)
  publishJavadoc: Bool = true (settings default for trait Publishable)
```

- The [provenance](../evaluation/index.md#provenance) of a default names its layer and the head of its rule, such as `settings default for root library`.
- The rule with the head `library` takes precedence over the schema default, so `javaVersion` is `17`, not `8`.
- The rule with the head `Publishable` matches `library`, because `Library` carries the trait `Publishable`.

### Head of a rule { #heads }

The head names what the rule matches, with no keyword such as `root` or `trait`.
It has five forms, each with a label in the provenance of a value.
In the labels of the table, `<layer>` names the layer of the rule:

| Head | Example | Matches | Provenance label |
| --- | --- | --- | --- |
| A root, by its [block name](../basics/index.md#roots) or its declared name | `library { javaVersion 17 }` | Every [definition](../basics/index.md#roots) of the root. | `<layer> default for root library` |
| A trait | `Publishable { publishJavadoc true }` | Every definition, record value and [active](../extensions/index.md#activation) extension whose declaration carries the trait. | `<layer> default for trait Publishable` |
| An intersection of traits | `A & B { … }` | Every definition, record value and active extension whose declaration carries all the traits. | `<layer> default for trait A & B` |
| A record | `Resources { memory 1024 }` | Every value of the record. | `<layer> default for record Resources` |
| An extension, by its block name or its declared name | `jvm { toolchain 21 }` | The extension, in each body where it is active. | `<layer> default for extension jvm` |

- A root or an extension has two names, and you can write either name in the head.
  `library { … }` and `Library { … }` match the same root, and the label names its block name.
- A rule whose head is an extension does not [activate](../extensions/index.md#activation) the extension.
  The evaluator uses the defaults of the rule where you activate the extension.
- An intersection names each trait once, and no record.
  `A & B` and `B & A` are the same head.
  A newline can follow `&`.
- In a configuration, only the head of a defaults rule can be an intersection.
- When the bare name of a head is ambiguous, qualify it by its package, as `tools.Publishable`.
  You can qualify each part of an intersection separately.
- A qualified head names a declared name, as `tools.Library`, and never a block name.
  See [Qualified names in a configuration](../packages/index.md#qualified-names).
- When several rules of one contributor match a value, the evaluator orders them by [specificity](#specificity).

With the schema of [Records and extensions merge](#deep-merge), a record in an intersection, as in `Jvmable & Resources { cpu 2 }`, is an error:

```text title="Diagnostics"
record 'Resources' cannot be combined in a trait intersection
```

When the first line of `workspace.xdls` is `package tools`, a head with a qualified block name, as `tools.library { javaVersion 17 }`, is an error:

```text title="Diagnostics"
unknown target 'tools.library' in a defaults rule; a qualified rule head names a declaration by its declared name; did you mean 'tools.Library'?
```

### Body of a rule { #rule-bodies }

In the body, you assign the properties that the definitions of the head accept.
A nested block of the body, for a record or an extension, is one step of a *path* from the head.
The rule sets only the values at the end of its paths.

```xdls title="deps.xdls"
record Dep {
  version: String = "0"
}

root Service {
  service {
    dep: Dep?
    tool: Dep?
    defaults: [default]?
  }
}
```

```xdl title="deps.xdl"
service {
  defaults [
    service { dep { version "1" } },
    Dep { version "2" },
  ]
  dep {}
  tool {}
}
```

[Open in playground](../../playground/#p1.VY6xCsIwEIYz5yl-MjuoY0Bc-gYdSwdpTgmUplxiFzl8dZu0SlyO__j--zil1JtpCOzQ0IyXBhbi6MNk0Sb20wMXmKPRojWHkNASL36g0oxVBhzNNkuuZUshjNXq6H57jiladHvsM5DVW1u-NXTl6oeyfJ37azAnA4EcSqn5R2ezgb7oViR6-yYn0R8.bGFuZ3VhZ2UvZGVmYXVsdHMvI3J1bGUtYm9kaWVz)

In the playground, the rules of the configuration pane are in the layer `playground`.
The effective definition of `deps.xdl` contains these values:

```text title="Effective definition of deps.xdl (excerpt)"
service (root Service)
  dep: Dep (config)
    version: String = "1" (playground default for root service)
  tool: Dep (config)
    version: String = "2" (playground default for record Dep)
```

- The rule `service { dep { … } }` matches the `dep` of `service`, and not its `tool`, though both have the type `Dep`.
- The rule `Dep { … }` matches every value of `Dep`, wherever it is, here `dep` and `tool`.
- At `dep.version`, both rules match, and the `service` rule takes precedence by [specificity](#specificity).
- The provenance names the head of the rule that takes precedence, and not the record that contains the property.
- At a union-typed property, a [typed record definition](../types/index.md#typed-record-definitions) names the branch.
  Without it, the evaluator infers the branch from the keys of the body, as in [structural inference](../types/index.md#structural-inference).
- When the body contains the block of an extension, the extension is active in everything that the rule matches.
- You cannot assign a `[default]` or a `[String: default]` property in a rule, at any depth.
- You cannot invoke a [preset](#presets) in a defaults rule.

An invocation of a preset `quiet` in a defaults rule is an error:

```text title="Diagnostics"
preset 'quiet' cannot be invoked in a defaults rule; presets can only be referenced from other presets
```

### Specificity { #specificity }

Several rules of one *contributor*, such as one Gradle plugin, can match one value.
The evaluator orders them by their *specificity*:

- The rule whose path names more enclosing blocks takes precedence, whatever its head.
- Between two rules whose paths have the same length, the more specific head takes precedence.
  From the least specific to the most specific, the heads are a trait, an intersection of traits, a record or an extension, and a root.

In `deps.xdl`, the path of `service { dep { … } }` names `dep`, and `Dep { … }` has an empty path ([Body of a rule](#rule-bodies)).
At `dep.version`, the `service` rule takes precedence.

The evaluator never orders the rules of two contributors by specificity.
It orders them by their [layers](#layers) and their authority, or they [conflict](#conflicts).

## Layers { #layers }

The host program orders the sources of defaults in *layers*:

- The schema defaults are the lowest layer.
- A value that you write in the configuration is in the highest layer, `config`.
- For a property with one value, a higher layer takes precedence over all the layers below it.
- A [list or a map](#lists-maps) composes instead, and a [record or an extension](#deep-merge) merges leaf by leaf.

Two contributors of one layer, such as two Gradle plugins, can also have an order, which the host program defines.
This order is their *authority*, and the contributor with the higher authority takes precedence.
The *priority* of a contribution depends on its layer, then on the authority of its contributor, then on the [specificity](#specificity) of its rule.

The host program defines the layers, and puts the rules of each file in a layer.
The evaluator composes the rules of another file only when a host program gives them to it.

- In a Gradle build, Gradle defines the layers and the authority of plugins.
  See [Which default takes precedence](../../gradle/builds/index.md#which-default-wins).
- In the [playground](../../playground/), the evaluator composes only the rules of the configuration pane, in one layer named `playground`.

## Composing lists and maps { #lists-maps }

A contribution to a list or a map composes with the other contributions to the property, by the rules of its operations.
At a list or a map property, a block is an *operation record* (op record), whose properties are the operations of the composition.
You write an op record in a rule or in a configuration.

```xdls title="tags.xdls"
root Library {
  library {
    tags: [String]?
    defaults: [default]?
  }
}
```

```xdl title="tags.xdl"
library {
  defaults [
    library {
      tags { seed ["core"] prepend ["base"] append ["audit"] }
    },
  ]
  tags { append ["app"] }
}
```

[Open in playground](../../playground/#p1.VYw7DsIwEERd-xSj1JyAhgsgGkrLxQYvkaUottZOgSLfPbEJEKqdffNRSt0khIyr74XkhUUD40EDmYZ0hrln8dNgL405ftI85sp32Yyiiz6WPzGY1vrffS9jQWJ2MN0jCHcWUTjyVEFPqQKK-0-z83kDpdXLaTtWf1d-sRhbqOgV.bGFuZ3VhZ2UvZGVmYXVsdHMvI2xpc3RzLW1hcHM)

In the effective definition, each element of the composed list has its provenance.
The playground names the file of its configuration pane `config.xdl`, so the elements of the rule are set in `config.xdl`:

```text title="Effective definition of tags.xdl (excerpt)"
library (root Library)
  tags: [String] (composed)
    [0]: "base" (config.xdl, playground)
    [1]: "core" (config.xdl, playground)
    [2]: "audit" (config.xdl, playground)
    [3]: "app" (config)
```

A list composes on three *planes*, one for each family of operations: the seed, the prepends and the appends.
The evaluator assembles the prepends, then the seed, then the appends.
The prepends and the appends are opposite planes.
Here, the `append` of the configuration has a higher priority than the `append` of the rule, so it is last.

A map composes in the same way.
In this pair, the rule and the configuration each have a `put`:

```xdls title="catalog.xdls"
root Catalog {
  catalog {
    versions: [String: String]?
    defaults: [default]?
  }
}
```

```xdl title="catalog.xdl"
catalog {
  defaults [
    catalog {
      versions { put [groovy: "4.0", junit: "5.10"] }
    },
  ]
  versions { put [junit: "5.11", kotlin: "2.2"] }
}
```

[Open in playground](../../playground/#p1.ZY7BCsIwEER7zlcMOZfQFr304sFP8GbJIWgt0ZBIui1Iyb-bRsWIp5ll5u1uURRH7xxhr0gZN2BhwCnzwNz7UTs7tugO5LUdWrxU7lJ-7i9qMrTmb5uCwALLF31q6BL1e-N7BQvuE6Eb4lfzowXfiIqXuE5WU5y2oq64jMtXJpRRJPuHs3Yd4Zsjo22cG9EkOLAn.bGFuZ3VhZ2UvZGVmYXVsdHMvI2xpc3RzLW1hcHM)

In the effective definition, each entry of the composed map has its provenance:

```text title="Effective definition of catalog.xdl (excerpt)"
catalog (root Catalog)
  versions: [String: String] (composed)
    "groovy": "4.0" (config.xdl, playground)
    "junit": "5.11" (config; overrides config.xdl, playground)
    "kotlin": "2.2" (config)
```

At `junit`, the `put` of the configuration takes precedence over the `put` of the rule, and the other keys compose.

Lists have six operations:

| Operation | Effect |
| --- | --- |
| `seed` | The value at this layer. It seals nothing, so the layers below and above still compose with it. Among several seeds, the seed of the highest priority takes precedence. |
| `prepend` | Elements at the start. A `prepend` is sticky, so it stays in the composition with the other layers. The `prepend` of the highest priority is first. |
| `append` | Elements at the end. An `append` is sticky, as a `prepend` is. The `append` of the highest priority is last. |
| `remove` | Elements to remove from the layers strictly below. A `remove` never matches an element of its own layer or of a layer above. |
| `reset` | A floor. The value at this layer is the value of the `reset`, and the evaluator drops the contributions below. Higher layers still compose on top. |
| `restrict` | A lock. The value at this layer is the value of the `restrict`, and higher layers have no effect on it. Lower layers still compose. |

Maps have six operations too, with `put` and `sort` in place of `prepend` and `append`:

| Operation | Effect |
| --- | --- |
| `seed` | The value at this layer. It seals nothing, so the layers below and above still compose with it. Among several seeds, the seed of the highest priority takes precedence. |
| `put` | Entries to add, or to replace. A `put` is sticky. Different keys never conflict. |
| `sort` | An order for the keys that it names, as written. The map gets no key from a `sort`, and a key that the map does not have has no effect. |
| `remove` | Keys to remove from the layers strictly below. A `remove` never matches a key of its own layer or of a layer above. |
| `reset` | A floor. The value at this layer is the value of the `reset`, and the evaluator drops the contributions below. Higher layers still compose on top. |
| `restrict` | A lock. The value at this layer is the value of the `restrict`, and higher layers have no effect on it. Lower layers still compose. |

- A bare literal is a `seed`, so `tags ["a"]` is `tags { seed ["a"] }`.
- `seed` seals nothing, `reset` seals below, and `restrict` seals above.
- An op record contains at most one of `seed`, `reset` and `restrict`.
  An empty op record, `{}`, is an error.
- In the value of an operation, such as a `put`, the order of the entries is as written.
  A `sort` contains an order too, for the keys that it names.
  When two contributors of one layer order the same keys differently, with no authority between them, the two orders [conflict](#conflicts).
  With an authority between them, the order of the higher authority takes precedence.
- In a [preset](#presets), a `remove` means "remove if present".
  The evaluator never warns when the `remove` matches nothing where you invoke the preset.

> **Warning: An empty seed is not an empty value**
>
> A bare `[]` or `[:]` is an empty seed.
> The sticky contributions of the other layers stay, so the value can still contain elements.
> The evaluator warns when elements remain.
> To empty the value in the configuration, write `{ reset [] }`, or `{ reset [:] }` for a map.

The evaluator warns in these cases, with no error:

- in a defaults rule, a `sort` that names a key that no contribution puts;
- in a defaults rule, a `remove` that matches nothing;
- an empty seed, when the value still contains elements.

## Records and extensions merge { #deep-merge }

A contribution to a record or to an extension merges with the other contributions, leaf by leaf.
Each contributor sets some of the leaves, and the leaves of all the contributors merge.

Take the root `Service`, with a `Resources` record and a `jvm` extension.
In the configuration, you set `resources.cpu`, and append `-Xlog:gc` to `args`:

```xdls title="service.xdls"
trait Jvmable {
  placeholder: Bool?
}

record Resources {
  cpu: Int = 1
  memory: Int = 512
}

root Service with Jvmable {
  service {
    name: String
    resources: Resources
  }
}

extension jvm for Jvmable {
  jvm {
    args: [String]?
    toolchain: Int = 17
  }
}
```

```xdl title="service.xdl"
service {
  name "web"
  resources { cpu 2 }
  jvm {
    args { append ["-Xlog:gc"] }
  }
}
```

This example requires a host program with a `plugin` layer and a `settings` layer, such as Gradle.
The descriptor of the Gradle plugin `com.acme.jvm` contains this rule:

```xdl title="com.acme.jvm.xdl (excerpt)"
plugin {
  defaults [
    service {
      resources { memory 1024 }
      jvm {
        toolchain 21
        args { append ["-server"] }
      }
    },
  ]
}
```

The settings file of the Gradle build contains this rule:

```xdl title="settings.gradle.xdl (excerpt)"
settings {
  defaults [
    service {
      jvm {
        args { append ["-Xmx4g"] }
      }
    },
  ]
}
```

The evaluator merges the values of the three sources:

```text title="Effective definition of service.xdl"
service (root Service)
  name: String = "web" (config)
  resources: Resources (config)
    cpu: Int = 2 (config)
    memory: Int = 1024 (plugin default for root service)
  jvm (extension jvm)
    args: [String] (composed)
      [0]: "-server" (com.acme.jvm, plugin)
      [1]: "-Xmx4g" (settings.gradle.xdl, settings)
      [2]: "-Xlog:gc" (config)
    toolchain: Int = 21 (plugin default for root service)
```

- The block of a record or an extension that you write in the configuration merges into the composed default, and does not replace it.
  Here, `cpu` is set in the configuration, and `memory` in the plugin.
- A list or a map inside a record or an extension composes with the [operations](#lists-maps), as `args` does.
- When the body of a rule contains the block of an extension, the extension is active.
  See [Activation](../extensions/index.md#activation).
- When a rule has a body for a record-typed property, the evaluator builds the record, also where you do not write it in the configuration.
- In a map of records, the values of one key merge leaf by leaf too.

## Conflicts { #conflicts }

The evaluator composes the values cell by cell.
A property with one value is one *cell*, and each element or key of a list or a map is a cell.
When one key conflicts, the other keys of the map still compose.

Two contributions *poison* their cell when they differ, and the evaluator cannot order them.
The evaluator cannot order two contributions in these cases:

- they are from two contributors of one layer, with no authority between the contributors;
- they are from two rules of one contributor, with the same specificity.

For example, these pairs conflict: two seeds that differ, two `prepend` operations with no order between them, and two `restrict` locks that differ.
Equal contributions never conflict.
Some pairs of operations commute, so they never conflict either:

- a `prepend` and an `append`, which are on opposite [planes](#lists-maps);
- a `remove`, which matches only the contributions below it;
- two operations on different keys of a map.

The evaluator warns about a poisoned cell where it assembles the sources.
It reports an error at each definition with a property whose value depends on the cell.
Here, two rules of `workspace.xdl` have different values for `tags`:

```xdl title="workspace.xdl"
workspace {
  defaults [
    library { tags ["a"] },
    library { tags ["b"] },
  ]
}
```

This example requires a host program that puts this file in a layer, such as `settings`, and evaluates `library.xdl` of [Defaults rules](#rules) with it.
The evaluator then reports:

```text title="Diagnostics"
conflicting defaults for property 'tags' on root 'Library': root library and root library (defined at the same specificity; escape: a differentiating specificity rank)
conflicting defaults for property 'tags' on 'library': root library and root library (defined at the same specificity; escape: a differentiating specificity rank); set it explicitly to resolve the conflict
```

To remove the conflict, use one of these:

- an authority between the two contributors, or, within one contributor, a rule of another specificity;
- a `reset` at a higher priority, which seals below;
- for a list, one of the two contributions on the other plane, `prepend` or `append`;
- for a property with one value, a value that you write in the configuration.

For a list or a map, the conflict stays when you write a value in the configuration, unless it is a `reset`.
Any other value composes with the poisoned value.

## Presets { #presets }

The rules of a `[default]` list are ambient, because the evaluator uses them wherever they match.
A *preset* is a rule with a name, which the evaluator uses only where you [invoke](#invoke-preset) it.
Presets are the value of a `[String: default]` property of a root, beside its `[default]` rules:

```xdls title="workspace.xdls"
trait Publishable {
  publishJavadoc: Bool?
}

root Library with Publishable {
  library {
    name: String
    javaVersion: Int = 8
    tags: [String]?
  }
}

root Workspace {
  workspace {
    defaults: [default]?
    presets: [String: default]?
  }
}
```

```xdl title="workspace.xdl"
workspace {
  presets [
    java17Lib: library {
      javaVersion 17
      publishJavadoc true
    },
  ]
}
```

[Open in playground](../../playground/#p1.ZVDLCsIwEOy5XzEf4MWTEhDBm-JBEPQgPWw1ajQ2stlaRPrrYvpArZ6yO7M7s5Moip7CZASLPLXGHym1Go8YuDb9jG60c1uFiXN2HJdxzM4J5iZl4jsKI8e_VduSVQ1kdNEKS2GTHWrgFCRXmr1xmcI0E4wwrAmhg1fYNKPJOGDl23Dt-OyvtG0cik4H7PSecivVdlvW6yEFa6_lo6rwzVfyXal2Hpv3pf1ByKp-MnVCoD9owe6fQTjXNVP2wpMEsxc.bGFuZ3VhZ2UvZGVmYXVsdHMvI3ByZXNldHM)

- Each entry of the map is `name: Head { body }`, with the name of the preset as its key.
- The key is an identifier, because you write it before a block, where you invoke the preset.
  A string key that is not an identifier, such as `"my lib!"`, is an error.
- A preset has a head and a body, as an ambient rule has, with the limits of [Preset heads and references](#preset-heads).

### Invoke a preset { #invoke-preset }

You invoke a preset by its name.
Where you write the name depends on the head of the preset:

- **A root:** at the top level, in place of the block name of the root, as `java17Lib { … }`.
- **A record:** before the block of a value of the record, as `jvm bigMem { … }`.
  The value is at a property of the record type, or at a union-typed property with the record as a branch.
- **An extension:** in place of the block of the extension, as `fast { … }`.
  You [activate](../extensions/index.md#activation) the extension with it.

With `workspace.xdl` of [Presets](#presets), you invoke `java17Lib` at the top level of a file:

```xdl title="app.xdl"
java17Lib {
  name "app"
}
```

This file contains a `library` definition, with the same schema and the same validation as a plain `library` definition.
The evaluator uses the preset for this definition only.
This example requires a host program that puts `workspace.xdl` in a layer, named `settings` here:

```text title="Effective definition of app.xdl"
library (root Library)
  name: String = "app" (config)
  javaVersion: Int = 17 (settings preset 'java17Lib' for root library)
  publishJavadoc: Bool = true (settings preset 'java17Lib' for root library)
```

- The effective definition of `java17Lib { … }` is a plain `library`, and the name of the preset stays only in the provenance.
- A preset never hides a root, a record or an extension, because the evaluator resolves the names of the schema first.

A preset can also have a record or an extension as its head.
In this pair, the root `WebApp` declares a `presets` property, and you invoke the two presets in the same body:

```xdls title="web-app.xdls"
trait HotReloadable

record Jvm {
  heapMb: Int = 512
}

root WebApp with HotReloadable {
  webApp {
    port: Int = 8080
    jvm: Jvm?
    presets: [String: default]?
  }
}

extension HotReloadExtension for HotReloadable {
  hotReload {
    reloadDelayMs: Int = 0
  }
}
```

```xdl title="web-app.xdl"
webApp {
  presets [
    bigMem: Jvm { heapMb 4096 },
    fast: hotReload { reloadDelayMs 50 },
  ]
  jvm bigMem {}
  fast {}
}
```

[Open in playground](../../playground/#p1.bVDLTsMwECxXX_iF-QAOBlFUIiGEBBIg5QIHDlUPDtk0Rmkc2UsLivzv1I9AK3Fbz85rPZudnLJVmvFo-IU6o2pVdSSEpXdjazxvNxgF0JIayqrAU8-4wfz8Qvg9xxjGG1V3w4Cd5vbYI-p2aRtGYDCWJ4uFXMgIfmw3RYi5TRRLjtgVWL6y1f26QE2N-ux4FfY-pNIXU--06f_iHn6hxth_WrQTkovY-LinTn2Xbmokc8BB5dwGy6iq9LqkVBZj_hFcyusr-LNIaJTb33cQdhyEuUzMlYhnZ0OMXiRtmLz4AQ.bGFuZ3VhZ2UvZGVmYXVsdHMvI2ludm9rZS1wcmVzZXQ)

- `bigMem` has the record `Jvm` as its head, so you write it before the block of `jvm`.
- At a property of a record type, a name before the block names a preset of the record, and never the record itself.
  See [Records](../types/index.md#records).
- `fast` has the extension `hotReload` as its head.
  With `fast {}`, you activate `hotReload` with the values of the preset.
- You activate an extension at most once in a body, so `hotReload { … }` beside `fast {}` is an error.
- In the effective definition, `jvm` contains `heapMb 4096`, and `hotReload` contains `reloadDelayMs 50`.
  The labels of the two values name the presets, such as `playground preset 'fast' for extension hotReload`.

### Priority of a preset { #preset-priority }

Where you invoke a preset, values take precedence in this order, from the highest to the lowest:

1. A value that you write in the body of the invocation.
2. The preset, at the layer of the file where you invoke it.
3. The ambient defaults of the same layer, and all the defaults below it.

The defaults of a strictly higher layer still take precedence over the preset.

The label of a value names the layer of the file where you define the preset, such as `settings` in the effective definition of `app.xdl`.
The evaluator orders the composition by the layer of the file where you invoke the preset, and no label names that layer.
For example, in a Gradle project file, a preset of the settings file has the priority of the `project` layer.
The labels of its values name `settings`.

For a list or a map, the operations of a preset have the priority of operations written where you invoke the preset:

- they are above every rule of the file where you invoke the preset;
- they are above the operations of an enclosing invocation, so the innermost invocation takes precedence.

A conflict in the ambient defaults stays a conflict where you invoke the preset, unless the preset contains a `reset` for the value.

### Preset heads and references { #preset-heads }

The head of a preset names a root, a record or an extension, because you invoke a preset at the body of one of them.
It can also name another preset.
These rules apply to the heads of presets, and to the presets that you invoke in a preset:

- A trait or an intersection of traits is an error as the head of a preset.
- When the head names another preset, the new preset *refines* it, and the other preset is its *base*.
  A refining preset is a preset of the same root, extension or record as its base.
  It has the leaves of its base, and its own leaves.
  A refining preset is not a [refinement type](../types/index.md#refinements).
- For example, `veryHot: hot { upTo 45 }` of [Bundles](#bundles) refines `hot`.
  In a `climateControl` body, `thermals veryHot {}` has `upTo 45` from `veryHot`, and `fanSpeed 3` from `hot`.
- In the body of a preset, you can invoke another preset at a value or at the block of an extension, as in a configuration.
  Such an invocation is a *reference*, and you reuse one preset in another with it.
- The evaluator resolves the references once, when it composes the presets of all the sources.
- A cycle of references is a warning where you define the presets, and an error where you invoke a preset of the cycle.
- A preset cannot be the head of a defaults rule, and you cannot [invoke a preset in a defaults rule](#rule-bodies).
- A [doc comment](../basics/index.md#comments) before an entry is the documentation of the preset.
  The [language server](../../tools/xdl-lsp/index.md) shows it in completion and in hover.

For the trait `Publishable` as the head of a preset, the error is:

```text title="Diagnostics"
a preset head must name a root, extension, or record; 'Publishable' is a trait
```

For the preset `hot` as the head of a defaults rule, the error is:

```text title="Diagnostics"
preset 'hot' cannot head a defaults rule; a defaults rule names a root, extension, record or trait, and only another preset can refine a preset
```

### Bundles { #bundles }

A preset with invocations of other presets in its body is a *bundle*.
In the examples of this section, the schema is `climate.xdls`, and the presets are in `presets.xdl`, a file of the root `ClimateControl`:

```xdls title="climate.xdls"
root ClimateControl {
  climateControl {
    thermals: Thermals?
    presets: [String: default]?
  }
}

type Thermals = Heating | Cooling

record Heating {
  upTo: Int
  fanSpeed: Int?
  overshoot: Int?
}

record Cooling {
  downTo: Int
}
```

```xdl title="presets.xdl"
climateControl {
  presets [
    hot: Heating {
      upTo 30
      fanSpeed 3
    },
    // refines hot
    veryHot: hot {
      upTo 45
    },
    mild: Heating {
      upTo 20
    },
    warm: Heating {
      upTo 25
    },
    relaxedHot: climateControl {
      thermals hot { overshoot 2 }
    },
    // relaxedHot, with warm instead of hot
    relaxedWarm: relaxedHot {
      thermals warm {}
    },
  ]
}
```

- `relaxedHot` is a bundle, because its body has an invocation of `hot` at `thermals`, a union-typed property.
- `veryHot` refines `hot`, and `relaxedWarm` refines `relaxedHot`, with `warm` in place of `hot`.

These examples require a host program that puts `presets.xdl` in a layer, such as `settings`.
Each example is a second file of the host program, such as `home.xdl`, with a preset at its top level.

The evaluator applies a preset once at each position:

- **An invocation of a preset that is already applied composes.**
  When you invoke the preset again at its position, only the body of the invocation counts.
  The values that the bundle sets in its invocation of the preset stay.
  `relaxedHot { thermals hot {} }` still has `upTo 30`, `fanSpeed 3` and `overshoot 2`.
  The base of a refining preset counts as applied too.
  Where `veryHot` is applied and you invoke `hot` again, `upTo 45` stays.
  The evaluator also warns, because `veryHot` is more specific than `hot`.
- **An invocation of another preset composes on top.**
  The first preset stays applied.
  Where the new preset has a value for a property, its value takes precedence, and every other value stays.
  `relaxedHot { thermals mild {} }` has `upTo 20` from `mild`, and still has `fanSpeed 3` from `hot` and `overshoot 2` from `relaxedHot`.
- **Name the most specific preset that is applied.**
  When you name a position less specifically than the preset applied there, the evaluator warns.
  The preset stays applied, but your text does not name it.
  The evaluator does not warn when you invoke the most specific preset again, or write a plain block, such as `thermals { fanSpeed 1 }`.

For `relaxedHot { thermals Heating { fanSpeed 1 } }`, the warning is:

```text title="Diagnostics"
preset 'hot' is still applied here by preset 'relaxedHot'; use 'hot { … }' instead of 'Heating { … }' to avoid confusion
```

In the presets of one contributor, a value can be set in three places.
From the highest to the lowest, they are the preset itself, a preset invoked in its body, and its base.
In a refining preset, you can replace a preset invoked in its base with another preset at the same position.
`relaxedWarm {}` has `upTo 25` from `warm`, and still has `fanSpeed 3` from `hot` and `overshoot 2` from `relaxedHot`.
