# How XDL works in Gradle

You configure a Gradle build in XDL with [declarative plugins](../../glossary/index.md#declarative-plugin).
Plugin authors write the plugins, and build authors write the build files that use them.
On this page, you see how these pieces fit, and which page to read about each piece.

## Two roles { #roles }

A build has two parts: the [build definition](../../glossary/index.md#build-definition), what to build, and the [build logic](../../glossary/index.md#build-logic), how to build it.
With XDL, the two parts are in separate files.
You write each part in one of two roles:

- **Build authors** write the build definition: the settings file, `settings.gradle.xdl`, and a project file for each project, `build.gradle.xdl`.
  These files contain only data, in the [configuration language](../../language/basics/index.md#two-languages), and no code.
- **Plugin authors** write the build logic, in [declarative plugins](../plugins/index.md).
  A plugin contains a schema, a [plugin descriptor](../../glossary/index.md#plugin-descriptor), and [reactions](../../glossary/index.md#reaction) in JVM code.
  The schema declares the blocks and properties that the build files can contain.

A role is about the work, not about the person.
A software developer is mostly a build author, and the author of a published plugin is a plugin author.
A build engineer has both roles, and writes the plugins local to the build and the settings file.
A build engineer sets the conventions of the build, as [defaults](../builds/index.md#which-default-wins) in the schemas, the plugin descriptors and the settings file.
A build engineer also cares about the performance, the stability and the maintenance of the build.
The starter build of [Create new builds](../../get-started/new-builds/index.md) has such a local plugin, in `build-logic/`, next to the build that uses it.

## A run of the starter build { #starter-run }

This is a run of the task `greet` in the starter build, from the settings file to the task.

### Settings file { #settings-file }

Gradle first reads the settings file.
Then Gradle applies the plugin `com.example.greeting`, from the included build `build-logic`, and includes the project `app`.

```xdl title="settings.gradle.xdl (excerpt)"
settings {
  rootProject {
    name "greeting-demo"
  }
  pluginManagement {
    includedBuilds ["build-logic"]
  }
  plugins [{ id "com.example.greeting" }]
  include ["app"]
}
```

### Project file { #project-file }

Next, Gradle reads the project file of `app`, a configuration in the [configuration language](../../language/basics/index.md#two-languages).
It contains only data, in the concepts of the domain: a greeting app, and who it greets.

```xdl title="app/build.gradle.xdl (excerpt)"
greetingApp {
  recipient "world"
}
```

### Schema { #schema }

The plugin declares these concepts in its schema: `greetingApp`, its properties and their types.
Gradle and your editor validate the project file against the schema.
`greeting` has a default, so you can leave it out of the project file.

```xdls title="demo-plugin.xdls (excerpt)"
/// A greeting application.
root GreetingApp {
  greetingApp {
    /// Who to greet.
    recipient: String
    /// The greeting word.
    greeting: String = "Hello"
  }
}
```

### Plugin descriptor { #plugin-descriptor }

The plugin descriptor contains the name and the description of the plugin, and lists its reaction.

```xdl title="com.example.greeting.xdl (excerpt)"
plugin {
  displayName "Greeting"
  description "Adds a greeting to your build."
  reactions [:com.example.greeting.GreetingReaction]
}
```

### Effective definition { #effective-definition }

Gradle merges the project file with the defaults into its [effective definition](../../glossary/index.md#effective-definition).
It contains the value of each property and, in parentheses, its [provenance](../../glossary/index.md#provenance), where the value comes from.

```text title="Effective definition of app/build.gradle.xdl"
greetingApp (root GreetingApp)
  recipient: String = "world" (config)
  greeting: String = "Hello" (default)
```

### Reaction { #reaction }

Gradle runs the reaction with this effective definition.
The reaction reads it through the [facade](../../glossary/index.md#facade) `GreetingApp`, a Java interface that Gradle generates from the schema.
It registers the task `greet`, and binds the immutable data of the effective definition to the task.

```java title="GreetingReaction.java (excerpt)"
public class GreetingReaction implements Reaction<GreetingApp, Project> {

    @Override
    public void on(GreetingApp data, Project context, ReactionScope scope) {
        String greeting = data.greeting().get();
        String recipient = data.recipient().get();
        context.getTasks().register("greet", task ->
            task.doLast(t -> System.out.println(greeting + ", " + recipient + "!")));
    }
}
```

### Run of `greet` { #run-of-greet }

When you run `greet`, it prints the greeting.
`Hello` comes from the schema default, and `world` from the project file.

```console title="Terminal"
$ ./gradlew -q :app:greet
Hello, world!
```

[Open in playground](../../playground/#p1.XY0xCsMwFEM9-xTCB4j3QoZM7d5C55B8EoPxN58PHUpO1EvWTWoXOkp6kowxL-89BixCpCEtGHOOYRo1cOqsMCvO32jIGU-LhlYNfCbuK0P5CLvdFZpCDpT0hKtKKTT2ttLv8MEyH4VqVR493IViZFfizW72_7k9wJWVOLvCvAE.Z3JhZGxlL2ludGVncmF0aW9uLyNzdGFydGVyLXJ1bg)

These are excerpts of the files that [`gradle init --type basic --dsl xdl`](../../get-started/new-builds/index.md) writes.

## What happens at configuration time { #configuration-time }

Any build with XDL has the same pieces as the starter build.

![The pieces of a Gradle build with XDL](xdl-build.svg)

A declarative plugin, local to the build or published, contains a schema, a plugin descriptor and reactions. The schema declares the blocks and properties that build files can contain. The descriptor lists the reactions, and contains defaults and presets. The build files, settings.gradle.xdl and a build.gradle.xdl for each project, contain only data. Gradle reads the schemas, the reactions and the defaults from the plugins, and the data from the build files. It validates the build files, composes their effective definitions, then runs the reactions, which configure the projects with their tasks and dependencies.

Gradle reads the files of the build in this order:

1. It reads the settings file in two passes.
   In the first pass, Gradle applies the plugins.
   Then Gradle composes the defaults of the settings file and of the plugins, in their [layers](../builds/index.md#defaults-and-their-layers).
   In the second pass, Gradle validates the file against the schemas of the plugins and the [bootstrap schema](../../glossary/index.md#bootstrap-schema), with these defaults.
   Then Gradle runs the [reactions](../plugins/index.md#reactions) of the plugins on the settings.
   For the details, see [Structure of `settings.gradle.xdl`](../builds/index.md#settings-structure).
2. It evaluates each project file against the same schemas, with the same defaults.
   To evaluate a file, Gradle validates it, and composes its [effective definition](../../glossary/index.md#effective-definition).
   When a file has an error, Gradle fails the build, and shows the file, the line and the error.
3. It runs the reactions of the plugins on the effective definition of each project.
   The reactions configure the projects, for example with tasks such as `greet`.

With XDL, only the configuration of a build changes.
Gradle runs the tasks of the projects as in any Gradle build, with [incremental builds](https://docs.gradle.org/current/userguide/incremental_build.html) and the [build cache](https://docs.gradle.org/current/userguide/build_cache.html).

> **Note: Configuration Cache and Isolated Projects** { #configuration-cache }
>
> A build with XDL works with the [Configuration Cache](https://docs.gradle.org/current/userguide/configuration_cache.html) and with [Isolated Projects](https://docs.gradle.org/current/userguide/isolated_projects.html).
> A build file contains only data, so it contains no code that configures another project.
> Gradle passes each reaction only the project that it configures.
> When your reactions configure only that project, the build remains compatible with Isolated Projects.
> When Gradle creates a build with `gradle init`, it turns on the Configuration Cache for that build.

## In your editor { #editor }

![How the language server reads the schemas of a build](xdl-editor.svg)

xdl-gradle-sync configures the build once, and writes its schemas. The language server, xdl-lsp, reads these schemas, and validates the build files as you type. The editor shows completion, diagnostics and the provenance of each value.

The [language server](../../glossary/index.md#language-server) of your editor never runs Gradle.
It reads the schemas of a build under `.gradle/xdl/`.
[xdl-gradle-sync](../../tools/xdl-gradle-sync/index.md#what-it-does) configures the build once, and writes them there.
Then, as you type, the server validates the build files against the same schemas as Gradle, and offers completions.
With *Explain Value at Cursor* and *Show Effective Definition*, the editor shows where each value is set.
See [Where values are set](../../tools/editors/features/index.md#where-values-are-set).
Run the sync again when the plugins of the build change.
See [When to re-sync](../../tools/xdl-gradle-sync/index.md#when-to-re-sync).

Your coding agent reads the same schemas, and where each value is set, with [`xdl-lsp-client`](../../tools/xdl-lsp-client/index.md).
With these schemas, the build is a [self-describing build](../../glossary/index.md#self-describing-build), so your agent works with plugins that it was never trained on.

## What the distribution includes, and what you provide { #what-the-distribution-includes }

- The Gradle distribution includes XDL, the bootstrap schema, and the [tools](../../tools/distribution/index.md) for editors and coding agents.
- Only the distribution includes XDL, so no plugin can add XDL to a Gradle version.
  A Gradle version that does not include XDL does not read `.gradle.xdl` files.
  To choose a version that includes XDL, see [Update the Gradle wrapper](../../get-started/existing-build/index.md#wrapper).
- The distribution also includes the `declarative-plugins` plugin, which builds declarative plugins.
  See [Build of the plugin project](../plugins/index.md#build-setup).
- Gradle has no roots of its own for project files, so plugins contribute all of them.
- There are no published declarative plugins for Java, Kotlin or Android projects yet ([Roadmap](../../resources/roadmap/index.md#2027)).
  For such a project, you write a declarative plugin in your build, such as the plugin in `build-logic/` of the starter build.

A build with XDL is a Gradle build, so it works with [Develocity](https://develocity.ai) and its Build Scans.

## Where to read next { #next }

1. [Language basics](../../language/basics/index.md), if the syntax of XDL is new to you, because the pages below have examples in it.
2. [Configure a Gradle build](../builds/index.md): the settings file, the project files, the layers of defaults, and presets.
3. [Write declarative plugins](../plugins/index.md): the schema, the plugin descriptor, the reactions and the generated facades.
   Plugin authors write the schema in the [schema language](../../language/basics/index.md#two-languages).
4. [Work with other plugins](../other-plugins/index.md): depend on a plugin, share a schema, extend the model of a plugin, and expose an API for plugins.
5. [xdl-gradle-sync](../../tools/xdl-gradle-sync/index.md): what the sync writes, and when to run it again.
6. [Performance](../performance/index.md): how fast Gradle configures a build with XDL, and why.
