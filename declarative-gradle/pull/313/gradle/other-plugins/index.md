# Work with other plugins

XDL has no API for the [build logic](../../glossary/index.md#build-logic) of plugins to work together.
Plugins work together through their [schemas](../plugins/index.md#the-schema), and through the Gradle API.
The two sections of this page have different samples.
[Work with declarative plugins](#declarative) is about [declarative plugins](../../glossary/index.md#declarative-plugin) that work with each other.
[Wrap existing plugins](#wrap) is about a declarative plugin that applies and configures plugins that are not declarative.

## Work with declarative plugins { #declarative }

[Download sample](../../samples/other-plugins.zip)

The examples of this section are from one build.
Its `build-logic` contains two plugins, `com.example.greeting` and `com.example.docs`, and a library that both plugins share.
Its greeting plugin is a smaller version of the plugin of [Write declarative plugins](../plugins/index.md).

```text title="File tree"
build-logic/
├── docs/              # the plugin com.example.docs
│   ├── src/main/
│   │   ├── java/com/example/docs/
│   │   │   ├── DocsSiteReaction.java
│   │   │   └── MentionReaction.java
│   │   └── xdl/
│   │       ├── com.example.docs.xdl
│   │       └── docs.xdls
│   └── build.gradle.xdl
├── greeting/          # the plugin com.example.greeting
│   ├── src/main/
│   │   ├── java/com/example/greeting/
│   │   │   ├── GreetingReaction.java
│   │   │   └── Greetings.java
│   │   └── xdl/
│   │       ├── com.example.greeting.xdl
│   │       └── greeting.xdls
│   └── build.gradle.xdl
├── greeting-common/   # the library: the shared trait and its reaction
│   ├── src/main/
│   │   ├── java/com/example/greeting/common/
│   │   │   └── DocumentedReaction.java
│   │   └── xdl/
│   │       └── common.xdls
│   └── build.gradle.xdl
└── settings.gradle.xdl
```

In the settings file, you declare both plugins:

```xdl title="settings.gradle.xdl"
settings {
  rootProject {
    name "other-plugins"
  }
  pluginManagement {
    includedBuilds ["build-logic"]
  }
  plugins [
    { id "com.example.greeting" },
    { id "com.example.docs" },
  ]
  include [
    "app",
    "docs",
  ]
}
```

In `app/build.gradle.xdl`, you configure the [root](../../language/basics/index.md#roots) `greetingApp` of the greeting plugin.
In `docs/build.gradle.xdl`, you configure the root `docsSite` of `com.example.docs`:

```xdl title="app/build.gradle.xdl"
greetingApp {
  recipient "world"
  mention {
    page "index"
  }
}
```

```xdl title="docs/build.gradle.xdl"
docsSite {
  title "Greeting docs"
  publishDocs true
}
```

Each task that the plugins register prints one line:

```bash title="Terminal"
./gradlew -q :app:greet :app:mention :app:docs :docs:docs :docs:site
```

```text title="Output"
Hello, world!
On index, for world: Hello, world!
Docs of :app
Docs of :docs, published
Site: Greeting docs
```

### Depend on another plugin { #depend }

When your plugin depends on another plugin, declare the other plugin in the `plugins [ … ]` list of your [descriptor](../plugins/index.md#the-descriptor).
The descriptor of `com.example.docs` has `com.example.greeting` in its `plugins` list:

```xdl title="build-logic/docs/src/main/xdl/com.example.docs.xdl"
plugin {
  displayName "Greeting docs"
  description "Documents the greetings of your build."
  plugins ["com.example.greeting"]
  reactions [
    :com.example.docs.DocsSiteReaction,
    :com.example.docs.MentionReaction,
    :com.example.greeting.common.DocumentedReaction,
  ]
}
```

For the effects of this declaration, see [Plugin descriptor](../plugins/index.md#the-descriptor).
When Gradle applies your plugin, it applies the other plugin too.
In each project, the [reactions](../plugins/index.md#reactions) of the other plugin run before yours, unless the two plugins are in a cycle of dependencies.

Your plugin project also requires the other plugin on its classpath.
Declare it in the `dependencies { }` block of the `declarativePlugins` root, as `{ project ":greeting" }` for a plugin project of the same build:

```xdl title="build-logic/docs/build.gradle.xdl"
declarativePlugins {
  dependencies {
    api [{ project ":greeting-common" }]
    implementation [{ project ":greeting" }]
  }
}
```

Use `api` when your [schema types](../../glossary/index.md#schema-type) carry the [traits](../../language/extensions/index.md#traits) of the other plugin, because your [generated facades](../plugins/index.md#generated-facades) then extend its facades.
Otherwise, `implementation` is enough.
The root `DocsSite` carries the trait `Documented` of the library `greeting-common`, so the library is an `api` dependency.
No schema type of `com.example.docs` carries a trait of the greeting plugin, so the greeting plugin is an `implementation` dependency.
Without the dependency on the other plugin, the code generator rejects the descriptor.
For example, take a version of `com.example.docs` that has no dependency on the greeting plugin, and whose schema imports nothing from it.
With this version, `./gradlew :docs:site` fails:

```text title="Output"
Execution failed for task ':build-logic:docs:xdlCodegen' (registered by plugin 'xdl-gradle-plugin').
> com.example.docs.xdl:4:12:plugin id 'com.example.greeting' does not resolve on this plugin's dependency classpath or its sibling configs
```

When your schema imports a [package](../../language/packages/index.md#packages) of the other plugin, the code generator rejects the schema first, as in [Extend the model of another plugin](#extend).

Without the `plugins [ … ]` list, Gradle does not apply the other plugin for you.
When you declare both plugins, they have no dependency, and Gradle runs their reactions in no defined order.

### Share a schema and its reactions { #shared-schema }

Plugins can share schema types and traits, and the reactions for them.
Put the shared schema and its reactions in a library project that has no descriptor.
In its project file, use the `declarativePlugins` root too.
The library `greeting-common` contains the trait `Documented`, and a reaction that registers a `docs` task:

```xdl title="build-logic/greeting-common/build.gradle.xdl"
declarativePlugins {}
```

```xdls title="build-logic/greeting-common/src/main/xdl/common.xdls"
package com.example.greeting.common

/// A component with documentation.
trait Documented {
  publishDocs: Bool?
}
```

```java title="build-logic/greeting-common/src/main/java/com/example/greeting/common/DocumentedReaction.java (excerpt)"
public class DocumentedReaction implements Reaction<Documented, Project> {
    @Override
    public void on(Documented data, Project context, ReactionScope scope) {
        String path = context.getPath();
        Provider<String> docs = data.publishDocs().orElse(false)
                .map(publish -> "Docs of " + path + (publish ? ", published" : ""));
        context.getTasks().register("docs", task -> task.doLast(t -> System.out.println(docs.get())));
    }
}
```

For each plugin that uses the library:

- declare the library in the `dependencies { }` block of the plugin project;
- import the package of the library in the schema, and put the shared traits on the roots;
- list the shared reactions in the `reactions [ … ]` list of the descriptor.

Here are the three steps for the greeting plugin:

```xdl title="build-logic/greeting/build.gradle.xdl"
declarativePlugins {
  dependencies {
    api [{ project ":greeting-common" }]
  }
}
```

```xdls title="build-logic/greeting/src/main/xdl/greeting.xdls"
package com.example.greeting

import com.example.greeting.common

/// The project-level root of the greeting plugin.
root GreetingApp with Documented {
  greetingApp {
    /// Who to greet.
    recipient: String
    /// The greeting word.
    greeting: String = "Hello"
  }
}
```

```xdl title="build-logic/greeting/src/main/xdl/com.example.greeting.xdl"
plugin {
  displayName "Greeting"
  description "Adds a greeting to your build."
  reactions [
    :com.example.greeting.GreetingReaction,
    :com.example.greeting.common.DocumentedReaction,
  ]
}
```

The steps are the same for `com.example.docs`.
Its project file and its descriptor are in [Depend on another plugin](#depend).
In its schema, the root `DocsSite` carries `Documented`:

```xdls title="build-logic/docs/src/main/xdl/docs.xdls (excerpt)"
package com.example.docs

import com.example.greeting.common

/// The project-level root of a documentation site.
root DocsSite with Documented {
  docsSite {
    title: String
  }
}
```

A shared reaction runs once for each [definition](../../language/basics/index.md#roots) of a root that carries its trait, also when the descriptors of several applied plugins list it.
Here, both descriptors list `DocumentedReaction`, but it registers only one `docs` task in `app`, and one in `docs`.

### Extend the model of another plugin { #extend }

A schema can declare an [extension](../../language/extensions/index.md#extensions) for a root, a record, an extension or a trait of another plugin.
The schema of `com.example.docs` imports the package of the greeting plugin, and declares the extension `Mention` for the root `GreetingApp`:

```xdls title="build-logic/docs/src/main/xdl/docs.xdls (excerpt)"
package com.example.docs

import com.example.greeting

/// A mention of the greeting of a [GreetingApp] in the documentation.
extension Mention for GreetingApp {
  mention {
    page: String
  }
}
```

Each definition of `GreetingApp` then accepts the block of the extension, as `mention { … }` in `app/build.gradle.xdl`.
The reaction of the extension can read the definition of `GreetingApp` that contains the `mention` block, with `scope.ancestor(GreetingApp.class)`:

```java title="build-logic/docs/src/main/java/com/example/docs/MentionReaction.java (excerpt)"
public class MentionReaction implements Reaction<Mention, Project> {
    @Override
    public void on(Mention data, Project context, ReactionScope scope) {
        Provider<String> recipient = scope.ancestor(GreetingApp.class).orElseThrow().recipient();
        Provider<String> message = context.getExtensions().getByType(Greetings.class).getMessage();
        Provider<String> mention = data.page()
                .zip(recipient, (page, name) -> "On " + page + ", for " + name + ": ")
                .zip(message, String::concat);
        context.getTasks().register("mention", task -> task.doLast(t -> System.out.println(mention.get())));
    }
}
```

For the import to resolve, the plugin project of `com.example.docs` depends on the greeting plugin, as in [Depend on another plugin](#depend).
Without this dependency, the code generator rejects the schema, and `./gradlew :app:mention` fails:

```text title="Output"
Execution failed for task ':build-logic:docs:xdlCodegen' (registered by plugin 'xdl-gradle-plugin').
> docs.xdls:3:1:imported package 'com.example.greeting' is not defined
```

Also declare the greeting plugin in your `plugins [ … ]` list, so that its reactions run before yours.

### Collaborate through an API for plugins { #collaboration }

The schema of a plugin is its API for [build authors](../../glossary/index.md#build-author).
To let other plugins use its build logic, a plugin can expose a second API, for plugins only.
Its reactions create this API on each project where they run, with the Gradle API.
[Reactions are stateless](../plugins/index.md#stateless), so the project contains the objects that plugins share.

A plugin can expose this API in two ways:

- **As a project extension.**
  The reaction of the plugin creates the project extension with `context.getExtensions().create(…)`.
  The reactions of other plugins find it with `context.getExtensions().getByType(…)`.
  A project extension is also part of the DSL of Kotlin and Groovy build scripts, so you can use it in these build scripts.
- **As a plugin type.**
  A [declarative plugin](../plugins/index.md#what-a-plugin-is) is a `Plugin<Settings>`, so it is not a project plugin.
  Instead, its reaction applies a project plugin that the declarative plugin contains.
  This project plugin is a class that implements `Plugin<Project>` and has methods for other plugins.
  The reactions of other plugins find it with `context.getPlugins().withType(…)`.
  Gradle runs the action of `withType` when a reaction applies the plugin, or at once when the plugin is already applied.

The greeting plugin exposes a project extension, `Greetings`, which contains the message that the `greet` task prints.
`Greetings` is a [managed type](https://docs.gradle.org/current/userguide/properties_providers.html#managed_types), an interface with a `Property` for each value.
Gradle instantiates it when the reaction creates the project extension.
The reaction sets the property from the providers of the facade, so the message stays [lazy](https://docs.gradle.org/current/userguide/lazy_configuration.html):

```java title="build-logic/greeting/src/main/java/com/example/greeting/Greetings.java (excerpt)"
public interface Greetings {
    Property<String> getMessage();
}
```

```java title="build-logic/greeting/src/main/java/com/example/greeting/GreetingReaction.java (excerpt)"
public class GreetingReaction implements Reaction<GreetingApp, Project> {
    @Override
    public void on(GreetingApp data, Project context, ReactionScope scope) {
        Greetings greetings = context.getExtensions().create("greetings", Greetings.class);
        greetings.getMessage().set(data.greeting().zip(data.recipient(),
                (greeting, recipient) -> greeting + ", " + recipient + "!"));
        Provider<String> message = greetings.getMessage();
        context.getTasks().register("greet", task -> task.doLast(t -> System.out.println(message.get())));
    }
}
```

`MentionReaction`, in [Extend the model of another plugin](#extend), finds this project extension with `getByType(Greetings.class)`.
The `mention` task reads the message only when it runs.

In both ways, the descriptors of the other plugins list your plugin in `plugins [ … ]`, so that your reactions run first and the API is ready.
Without the list, the two plugins have no dependency, and Gradle runs their reactions in no defined order.
In the sample, Gradle runs the reactions of `com.example.docs` first, so without its list, `./gradlew :app:mention` fails:

```text title="Output"
A problem occurred configuring project ':app'.
> Extension of type 'Greetings' does not exist. Currently registered extension types: [ExtraPropertiesExtension, VersionCatalogsExtension]
```

A change to the types of the API for plugins is a breaking change, as is a change to the names of the schema.

## Wrap existing plugins { #wrap }

[Download sample](../../samples/wrap-plugins.zip)

There are no published declarative plugins for Java, Kotlin or Android projects yet ([Roadmap](../../resources/roadmap/index.md#2027)).
A declarative plugin of your build can wrap the plugins that exist.
Its reactions apply them, and configure them from the values of the build files.
For the wrappers of the Java, Kotlin and Android plugins in a complete build, see [Explore a sample build](../../get-started/sample-build/index.md).

In the wrap-plugins sample, the greeting plugin wraps the `application` plugin of Gradle, which builds and runs a Java program:

```xdls title="build-logic/src/main/xdl/greeting.xdls"
package com.example.greeting

/// The project-level root of the greeting plugin.
root GreetingApp {
  greetingApp {
    /// The class of the program, with its `main`.
    mainClass: String
    /// Who to greet.
    recipient: String
    /// The greeting word.
    greeting: String = "Hello"
  }
}
```

```xdl title="app/build.gradle.xdl"
greetingApp {
  mainClass "com.example.app.Main"
  recipient "world"
}
```

[Open in playground](../../playground/#p1.ZZCxTsQwEESP1l8xcocETo9EgSigoeIk2rN8i2Nwsitn4ZDQ_TvOBUcn6OydtzNjbzYXl-LDu4-EwIOjLz9IJhcLkaYxGtN1HbY9QQq_UdDrTJ-UUZgV_AqtSmMh-SOm0ZmT-PA7vRPBt8FKtTvQnEP209TMakwsfrjCIWmPpBN2g0_jzp1W5uP9jN_gWcvcrxm99AzlJWVhC4UkiUb9x27PSx-47JeFNmo8bmEfKWe2VT6ao_n7hLUN7PnfeRH3VKV5bS0BW4Py3labHw.Z3JhZGxlL290aGVyLXBsdWdpbnMvI3dyYXA)

### Apply a plugin from a reaction { #wrap-apply }

A declarative plugin is a `Plugin<Settings>`, not a project plugin.
Its reactions apply the existing plugin to each project that uses its root, with `context.getPluginManager().apply(…)`.
The reaction of the `GreetingApp` root applies the `application` plugin:

```java title="build-logic/src/main/java/com/example/greeting/GreetingReaction.java (excerpt)" hl_lines="4"
public class GreetingReaction implements Reaction<GreetingApp, Project> {
    @Override
    public void on(GreetingApp data, Project context, ReactionScope scope) {
        context.getPluginManager().apply("application");
        JavaApplication application = context.getExtensions().getByType(JavaApplication.class);
        application.getMainClass().set(data.mainClass());
        Provider<String> greeting = data.greeting();
        Provider<String> recipient = data.recipient();
        context.getTasks().named("run", JavaExec.class,
                run -> run.getArgumentProviders().add(() -> List.of(greeting.get(), recipient.get())));
    }
}
```

### Map values onto a plugin { #wrap-map }

Get the project extension of the plugin with `context.getExtensions().getByType(…)`, and set its properties from the facade.
The reaction sets the main class of the `application` plugin, and passes the greeting and the recipient to the `run` task:

```java title="build-logic/src/main/java/com/example/greeting/GreetingReaction.java (excerpt)" hl_lines="5-10"
public class GreetingReaction implements Reaction<GreetingApp, Project> {
    @Override
    public void on(GreetingApp data, Project context, ReactionScope scope) {
        context.getPluginManager().apply("application");
        JavaApplication application = context.getExtensions().getByType(JavaApplication.class);
        application.getMainClass().set(data.mainClass());
        Provider<String> greeting = data.greeting();
        Provider<String> recipient = data.recipient();
        context.getTasks().named("run", JavaExec.class,
                run -> run.getArgumentProviders().add(() -> List.of(greeting.get(), recipient.get())));
    }
}
```

When a property of the project extension is lazy, give it the `Provider` of the facade, as in `getMainClass().set(data.mainClass())`.
Gradle then reads the value only when it uses it.

The program of `app` prints its two arguments:

```java title="app/src/main/java/com/example/app/Main.java (excerpt)"
public class Main {
    public static void main(String[] args) {
        System.out.println(args[0] + ", " + args[1] + "!");
    }
}
```

Run the program:

```bash title="Terminal"
./gradlew -q :app:run
```

Gradle builds and runs the program, which prints the greeting:

```text title="Output"
Hello, world!
```

### Put a plugin on the classpath { #wrap-classpath }

The plugins of Gradle, such as `java-library` and `application`, are in the distribution.
A published plugin is a dependency of your plugin project.
Declare it in the `dependencies { }` block of the `declarativePlugins` root, in the project file of your plugin project.
See [Build of the plugin project](../plugins/index.md#build-setup).

### Use the plugin in a reaction for a trait { #wrap-trait }

For one value, Gradle runs the reactions of a plugin for the traits before its reactions for the schema type, such as a root.
When a reaction for a trait runs, the reaction of the root has not applied the plugin yet.
Two ways work:

- Apply the plugin in the reaction for the trait too.
  When a plugin is already applied, `apply` does nothing.
- Register an action with `context.getPluginManager().withPlugin("java", …)`.
  Gradle runs the action when a reaction applies the plugin, or at once when the plugin is already applied.
  This also works when another plugin applies it.
