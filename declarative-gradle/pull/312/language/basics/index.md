# Language basics

On this page, you learn the parts that the files of the two languages of XDL share: roots, properties, separators, names and comments.
The definitions of the terms of XDL are in one place, in the [glossary](../../glossary/index.md).

> **Tip: Try it as you read**
>
> The [playground](../../playground/) runs the XDL tools on a schema and a configuration, in your browser, with no install.
> It validates the text and offers completions as you type, and formats a pane when you click its *format* button.
> Under a pair of the language pages, click *Open in playground* to open the pair in the playground.
> Look at the diagnostics and the [effective view](../../playground/#panes) as you change the text.
> An example that requires several files has no such link, and its text names these files.

## Two languages { #two-languages }

XDL, the eXtensible Data Language, has two languages.
The *schema language* is the language of `.xdls` files, which declare roots, [records](../types/index.md#records), [traits](../extensions/index.md#traits), [extensions](../extensions/index.md#extensions) and [type aliases](../types/index.md#type-aliases).
The *configuration language* is the language of `.xdl` files, which contain values for the roots of these schemas.
A configuration file contains only data, with no expressions and no functions.

A configuration contains only the blocks and properties that a schema declares, because the evaluator validates each of its values against the schemas.
In a configuration file, you cannot add a property or [activate](../extensions/index.md#activation) an extension that no schema declares.
You cannot change the type of a property either.

Most examples of the language pages are pairs, with the schema on the left and a configuration on the right:

```xdls title="hello.xdls"
root JavaLibrary {
  javaLib {}
}
```

```xdl title="hello.xdl"
javaLib {}
```

[Open in playground](../../playground/#p1.Y2BgUCrKzy9R8EosS_TJTCpKLKpUqOZSUMiC8BWqa7lquZA4AA.bGFuZ3VhZ2UvYmFzaWNzLyN0d28tbGFuZ3VhZ2Vz)

The schema `hello.xdls` declares the root `JavaLibrary`, with no properties.
The configuration `hello.xdl` is valid for this root, with no value.

A *host program* runs the evaluator on its configuration files, and gives it the schemas.
The host program also orders the sources of defaults in [layers](../defaults/index.md#layers).
These programs are host programs:

- Gradle, where declarative Gradle plugins contain schemas, and the files `settings.gradle.xdl` and `build.gradle.xdl` are configurations (see [How XDL works in Gradle](../../gradle/integration/index.md));
- the playground;
- the tools, such as the [language server](../../tools/xdl-lsp/index.md) and [`xdl-lsp-client`](../../tools/xdl-lsp-client/index.md).

To write configurations, read this page, [Types and values](../types/index.md), and the [activation of extensions](../extensions/index.md#activation).
To write schemas, read the language pages in their order.

## Roots and block names { #roots }

A *root* is the declaration of a kind of top-level body of a configuration file, with the properties of this body.
A root has a *declared name*, such as `JavaApplication`, and a *block name*, such as `javaApp`.

```xdls title="java.xdls"
root JavaLibrary {
  javaLib {}
}

root JavaApplication {
  javaApp {
    mainClassName: String
  }
}
```

```xdl title="app.xdl"
javaApp {
  mainClassName "my.App"
}
```

[Open in playground](../../playground/#p1.Y2BgSCvKzy9R8EosS_TJTCpKLKpUqOZSUMiC8BWqa7lqubjgShwLCnIykxNLMvPz4MqAYmC2gkJuYmaec05icbFfYm6qlUJwSVFmXjpQBmQGskoUdQpKuZV6QBkloCIA.bGFuZ3VhZ2UvYmFzaWNzLyNyb290cw)

- In a schema, the body of a root is one block, named by its block name, and never a bare list of properties.
- A configuration file contains one *top-level body*, the block name of a root followed by a block of values.
  The body can also start with the name of a [preset](../defaults/index.md#invoke-preset) of the root.
  This body is a *definition* of the root.
  Here, the top-level body of `app.xdl` has the block name `javaApp`, so it is a definition of `JavaApplication`.
- A configuration has no import.
  The evaluator finds the root by its block name in the *validation environment*, the schemas that the host program gives it.
- A schema file can contain many declarations: roots, records, traits, extensions and [type aliases](../types/index.md#type-aliases).
- A record and a trait have only a declared name.
  An extension has a declared name and a block name, as a root has.
- When roots of two [packages](../packages/index.md#packages) share a block name, you [qualify the block name](../packages/index.md#qualified-names) with the package of the root, as in `org.gradle.jvm.dsl.javaLib { … }`.

When the block name has a typo, as in `javaLibrary {}`, the evaluator reports it:

```text title="Diagnostics"
'javaLibrary' is not a valid root; did you mean 'javaLib'?
```

### One top-level body for each file { #one-body }

A configuration file contains one top-level body, so it contains the definition of one root.
A second top-level body is an error, even with the same block name:

```text title="Diagnostics"
multiple top-level bodies are not yet supported; found 'javaLib' and 'javaLib'
```

## Properties { #properties }

A schema declares each property with `name: Type`, in the body of a root, a record, a trait or an extension.
In a configuration, you assign a value to a property with `name value`.

```xdls title="library.xdls"
root JavaLibrary {
  javaLib {
    version: Int
  }
}
```

```xdl title="library.xdl"
javaLib {
  version 8
}
```

[Open in playground](../../playground/#p1.Y2BgMCvKzy9R8EosS_TJTCpKLKpUqOZSUMiC8MFsBYWy1KLizPw8KwXPvBKgQC1XLReyAqi0ggVQHAA.bGFuZ3VhZ2UvYmFzaWNzLyNwcm9wZXJ0aWVz)

- A space between the name and the value is necessary only where the two would otherwise form one token, as in `version 8`.
  `name"x"` and `ports[80]` are valid with no space.
- No `=` and no `:` stand between the name and the value.
  The form `name: value` is only for the entries of a [map](../types/index.md#maps).
- The order of the properties has no meaning, in a schema and in a configuration.
- In a body, you assign each property at most once.
- You assign the properties of a [trait](../extensions/index.md#traits) in the body of the root, the record or the extension that carries it.

With the schema `library.xdls`, `javaLib { version 8, version 9 }`, `javaLib { version = 8 }` and `javaLib { version: 8 }` are errors:

```text title="Diagnostics"
property 'version' is assigned more than once
unexpected '='; properties are separated from their values by whitespace
unexpected ':'; ':' is only valid inside '[...]' map literals
```

### Required, defaulted and optional properties { #required-defaulted-optional }

Each property is *required*, *defaulted* or *optional*, by the form of its declaration.
The three states differ when you leave the property out of a definition.

```xdls title="server.xdls"
root Server {
  server {
    // Required, so its value comes from the definition, a defaults rule or a preset.
    host: String
    // Defaulted, so a definition can leave it out.
    port: Int = 8080
    // Optional, so a definition can leave it out. It never has a default.
    banner: String?
  }
}
```

```xdl title="server.xdl"
server {
  host "example.com"
}
```

[Open in playground](../../playground/#p1.jZC9bsJAEIRJ66cYUSNDiSJFadJQRQpPsIEhPul8a_b2rEgR755zwIIy3f5-M7uLxVNrqo49baThpwHyPQTWa3zwXILxuEJWBM8YJRbioD0zTqY9vCOOPIUUPGhaQaZMSqyzViKhVkuDMdPbP2qn2Z-xdwvpa5Z5u67cdOQBiIMkRMrIKg8tN8igViG75HjBdrPdzKD3YVqS-A8Odo7E6dpO8t32lf8pKdFmm6-1dmkuzcN3piuw5Lf0Q2Rb_7Gs_V8.bGFuZ3VhZ2UvYmFzaWNzLyNyZXF1aXJlZC1kZWZhdWx0ZWQtb3B0aW9uYWw)

The [effective definition](../evaluation/index.md#effective-definition) of `server.xdl` contains the final value of each property, with its [provenance](../evaluation/index.md#provenance), where the value is set:

```text title="Effective definition of server.xdl"
server (root Server)
  host: String = "example.com" (config)
  port: Int = 8080 (default)
```

The value of `host` is the one that you wrote.
The value of `port` is its *schema default*, the value after `=` in its declaration.
`banner` has no line, because it has no value.

When you leave a property out, and no [defaults rule](../defaults/index.md#rules) or [preset](../defaults/index.md#presets) contains a value for it, the result depends on its state:

| Form | State | Result |
| --- | --- | --- |
| `name: Type` | Required. | The evaluator reports an error. |
| `name: Type = value` | Defaulted. | The value of the property is the schema default, with the provenance `default`. |
| `name: Type?` | Optional. | The property has no value, and no provenance. |

- **Required.** The effective definition must contain a value for each required property.
  This value can be set in the configuration, by a defaults rule or by a preset.
  The evaluator reports an error only when none of them contains a value for the property.
- **Defaulted.** A value that you write takes precedence over the schema default.
- **Optional.** `?` does not mark a type as nullable, as it does in Kotlin.
  The configuration language has no `null` value.
- **`?` belongs to the property, not to its type.** A list or a map property can be optional, as in `tags: [String]?`.
  `[String?]` is not a type.
- **A schema default is one literal.** Its type is a primitive type, a [refinement type](../types/index.md#refinements), or a [union](../types/index.md#unions) of these, as in `withDefault: StringOrSymbol = :default`.
  A list, a map or a record property has no schema default.
  For such a property, write the default in a defaults rule.

With the schema `server.xdls`, `server {}` is an error, because it has no value for `host`:

```text title="Diagnostics"
missing required property 'host' on 'server'
```

> **Warning: Optional and defaulted exclude each other**
>
> `port: Int? = 3` is a schema error, with the diagnostic `optional property 'port' cannot have a default value`.
> With a schema default, the value of the property is this default when you leave it out of a definition.
> An optional property has no value when you leave it out of a definition, and no defaults rule or preset sets a value for it.
> Choose one.

You cannot see in your configuration file whether a property is required, defaulted or optional, because its declaration is in the schema.
Set up the [language server](../../tools/xdl-lsp/index.md) early, so that your editor shows the type and the value of a property when you hover it.

## Separators { #separators }

Separators stand between the items of a block, a list or a map.
The two languages have different rules for newlines and commas.

```xdls title="points.xdls"
record Point { x: Int, y: Int }

root Polygon {
  polygon {
    points: [Point]
  }
}
```

```xdl title="points.xdl"
polygon {
  points [
    { x 1, y 2 },
    { x 3 y 4 }
    {
      x 5
      y 6
    },
  ]
}
```

[Open in playground](../../playground/#p1.Y2BgCCtKTc4vSlEIyM_MK1GoVqiwUvDMK9FRqATTCrVcXEX5-SVA6ZzK9Pw8hWouBYUCJDaIB9RYbKUQDTYhFihWy1XLVYCiHqRCIRqsHGiDgiHQeAUjhVoduIgxUMAEqBHMB5MKQFFTKKtSwQzMAmuIBZoOAA.bGFuZ3VhZ2UvYmFzaWNzLyNzZXBhcmF0b3Jz)

In the configuration language:

- A newline and a comma are both separators.
  Wherever a separator may stand, a run of separators may stand too.
- In a block, separators may stand before, between and after the assignments, but none is necessary.
  For example, `{ x 1, y 2 }` and `{ x 3 y 4 }` are both valid.
- In a list or a map, at least one separator stands between two items.
  Here, a newline stands between the second and the third points.
- A separator may also follow the `[` and precede the `]`, so `[1, 2,]` and `[,]` are valid.
  `[,]` is the empty list.
- Blank lines and comment lines may stand wherever a newline may.
- In a map entry, no newline stands between the key and its `:`.

In the schema language:

- A newline is only white space.
- In the body of a root, a record, a trait or an extension, a comma may stand between two properties, as in `record Point { x: Int, y: Int }`.
  A comma may also stand before the first property, after the last property, or twice in a row.
- In a refinement, commas stand between the values of a set, as in `it in [:debug, :info]`.
  Anywhere else in a schema, a comma is an error.
- You join the traits of a `with` clause, and the targets of a `for` clause, with `&` (see [Targets of an extension](../extensions/index.md#targets)).

In both languages:

- At the top level of a file, a comma is an error.
- The [formatter](../../tools/xdl-fmt/index.md) removes the commas of a block.
- When a block, a list or a map has a comma after its last item, the formatter writes one item on each line.
  The formatter does the same for the branches of a union with a `|` after its last branch.

In a list, `[1 2]` is an error, because it has no separator between its two elements:

```text title="Diagnostics"
expected ']'
```

## Names and keywords { #names-keywords }

Identifiers are ASCII.
Most keywords of the schema language are also valid names.
In this pair, `type`, `package`, `for` and `with` are names, in both languages:

```xdls title="manifest.xdls"
root Manifest {
  manifest {
    type: String
    package: String
    for: Coordinates
  }
}

record Coordinates {
  with: Int
}
```

```xdl title="manifest.xdl"
manifest {
  type "java"
  package "org.example"
  for {
    with 1
  }
}
```

[Open in playground](../../playground/#p1.VY4xDsIwEARd-xUrPwCJNi0VBRUvOAXHGIjPupwgCKXg59hRhJLyZlc7Z4z5CrPiRCl2flB8LNCvD0Df2Tc4q8QUZpCpvVPYso6lwYFZLjGR-qHAyU7Wim8LWyfz6ivqtcExaelsdFUGd6MnOfs3wbGEnR-pzw9febEtz9Uh7BfbDw.bGFuZ3VhZ2UvYmFzaWNzLyNuYW1lcy1rZXl3b3Jkcw)

- In the schema language, an identifier matches `[a-zA-Z_][a-zA-Z0-9_]*`.
- In the configuration language, a hyphen may also follow the first character, so an identifier matches `[a-zA-Z_][a-zA-Z0-9_-]*`.
  For example, `groovy-core: "v"` is a valid map entry.
- The ten *structural keywords* of the schema language, `package`, `import`, `root`, `record`, `trait`, `extension`, `type`, `with`, `for` and `closed`, are *contextual*.
  Where a name must stand, such a word is a name.
  A structural keyword can be one of these names:
  - roots, records, traits, extensions and type aliases;
  - properties and block names;
  - the segments of qualified names;
  - the traits of a `with` clause and the targets of a `for` clause;
  - union branches.
- Of these ten words, `closed` is the only modifier.
  Only a `closed` right before `root`, `record`, `trait` or `extension` is the modifier (see [Closed bodies](../extensions/index.md#closed)).
  Elsewhere, it is an ordinary name.
- `where`, `it`, `length`, `matches` and `in` are keywords only inside a refinement.
- `default` is the name of a built-in type, not a keyword (see [Properties for defaults rules and presets](../defaults/index.md#defaults-presets)).
- The names of the operations on lists and maps, such as `seed` and `append`, are property names (see [Composing lists and maps](../defaults/index.md#lists-maps)).
- The schema language has seven reserved names: `Bool`, `Int`, `Float`, `String`, `Symbol`, `true` and `false`.
  To use one of them as a name is an error.
- In the configuration language, only `true` and `false` are reserved.
  Every other keyword or reserved name of the schema language is an ordinary name in a configuration, as `type` is in `type "java"`.

In a schema, `record String {}` is an error.
In a configuration, `manifest { true "x" }` is an error:

```text title="Diagnostics"
'String' is a reserved keyword
'true' is a reserved keyword
```

## Comments and doc comments { #comments }

Both languages have line comments, which start with `//`, and doc comments, which start with `///`.
A doc comment, written in Markdown, is the documentation of the item that follows it.

```xdls title="java-library.xdls"
/// A Java library.
root JavaLibrary {
  javaLib {
    /// The Java version of the library.
    version: Int
  }
}
```

```xdl title="library.xdl"
javaLib {
  /// Bump only together with the CI toolchain image.
  version 17
  // an LTS release
}
```

[Open in playground](../../playground/#p1.TY0xDsIwDEU75xT_BERMSGzAVNSNXsAg0wSlMUpDUYV6d5IUEJv97P9-VVWD1ho7HGkkOHsOFKaVCiKxoGYheCngtuxlBnKsNbwERw6DFQ-5Iib28-THz22L2scEZjWrf1P27B_9HeLdhCgdJ0PA00ZTXIc6QXEXQ9bD9tRx1n4L15uiAHk07QmBHdPAqeIN.bGFuZ3VhZ2UvYmFzaWNzLyNjb21tZW50cw)

- A line comment contains the rest of its line, and may stand wherever a newline may stand.
- Neither language has a block comment.
- Inside a string, `//` is text, not a comment.
- A run of `///` lines is one doc comment, and belongs to the next item.
- In a schema, a doc comment stands before a top-level declaration, a property, or a branch of a union.
  Before a `closed` declaration, the doc comment stands before `closed`.
- In a configuration, a doc comment stands before a top-level body, a property assignment, a map entry or a list element.
- A doc comment anywhere else, or with no item after it, is a syntax error.
  For a plain remark, use `//`.
- With the [language server](../../tools/xdl-lsp/index.md), editors show doc comments in the hover and the completion.
- In a schema, a name in brackets in a doc comment, such as `[JavaLibrary]`, is a [doc reference](../packages/index.md#doc-references).
- A doc comment on the entry of a preset is the documentation of this preset (see [Preset heads and references](../defaults/index.md#preset-heads)).

A `///` between the name and the value of a property is a syntax error:

```text title="Diagnostics"
unexpected doc comment; doc comments must precede a top-level body, property, map entry, or list element
```
