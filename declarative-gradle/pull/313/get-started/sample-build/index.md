# Explore a sample build

Acme Store is a sample Gradle build that is configured fully in XDL.
It models an e-commerce product: shared libraries, backend services, an Android app, and internal tools.
Its projects contain no application code.

On this page, you clone Acme Store, let Gradle validate its files, and open it in your editor.
Then you read a project file, one of its plugins and its settings file.

> **Note: Plugins of this sample**
>
> The [declarative plugins](../../glossary/index.md#declarative-plugin) of Acme Store, such as `local.jvm-ecosystem`, belong to this sample only.
> They are in its `build-logic/` folder, and are not published.
> There are no published declarative plugins for Java, Kotlin or Android projects yet ([Roadmap](../../resources/roadmap/index.md#2027)).
> To use XDL in another build, start with [Create new builds](../new-builds/index.md).

## What you need { #what-you-need }

| You need | Why |
| --- | --- |
| Git | To clone the build. You do not need it when you download the build. |
| Java 17 or later | To run Gradle. Gradle downloads the JDKs of the build that are not installed: JDK 21 for its [daemon](https://docs.gradle.org/current/userguide/gradle_daemon.html#sec:daemon_jvm_criteria), and JDK 17 and JDK 21 as [toolchains](https://docs.gradle.org/current/userguide/toolchains.html) for the projects. |
| An Android SDK with platform 36 | For the Android app in `mobile/`. Set the `ANDROID_HOME` environment variable, or set `sdk.dir` in a `local.properties` file at the root of the build. |

The Gradle wrapper of the build downloads a Gradle version that includes XDL.

## Clone and run Acme Store { #build }

1. Clone the build:

   ```bash title="Terminal"
   git clone https://github.com/gradle/xdl-sample-build.git
   cd xdl-sample-build
   git checkout v0.6.0
   ```

   Without Git, download the build with this button, unzip it, and run the next steps in its folder:

   [Download Acme Store](https://github.com/gradle/xdl-sample-build/archive/refs/tags/v0.6.0.zip)
2. List the projects of the build:

   ```bash title="Terminal"
   ./gradlew projects
   ```

   On the first run, the wrapper downloads the Gradle distribution, and Gradle compiles the plugins in `build-logic/`.
   Then Gradle reads the settings file and every project file, and validates each file against its schemas.
   It prints the projects of the build, then `BUILD SUCCESSFUL`.

   If a file has an error, the task fails, and Gradle reports the file, the line and the error.
3. Write the schema universes of the build for your editor:

   ```bash title="Terminal"
   export PATH="$(./gradlew --quiet --print-tools-path)/bin:$PATH"

   xdl-gradle-sync sync .
   ```

   [xdl-gradle-sync](../../tools/xdl-gradle-sync/index.md) provides the [schema universes](../../glossary/index.md#schema-universe) of the build to your editor.
   For the details, see [In your editor](../../gradle/integration/index.md#editor).
   On its last line, `xdl-gradle-sync` prints `wrote ./.gradle/xdl/lsp/multiverse-v1.manifest`, then the counts of the universes, the builds and the schema projects that the [sync](../../glossary/index.md#sync) found.

   Without this step, your editor reports errors in the build files, because the [language server](../../glossary/index.md#language-server) does not have the schema universes of the build.
4. Open the build in your editor:

   1. Install the editor package for [IntelliJ IDEA](../../tools/editors/intellij/index.md), [VS Code](../../tools/editors/vscode/index.md), [Neovim](../../tools/editors/neovim/index.md) or [Emacs](../../tools/editors/emacs/index.md).
   2. Open the `xdl-sample-build` folder.
      In IntelliJ IDEA, use File | Open, and IntelliJ IDEA imports the folder as a Gradle build.
      In VS Code, run `code .` from the folder.
      In Neovim or Emacs, open a file of the build.
   3. Open `shared/util/build.gradle.xdl`.
      The editor shows no diagnostics.
      Hover `javaLibrary`, and the editor shows its kind and its qualified name in a tooltip.

   When the editor was open during the sync, the server loads the new schemas within 5 seconds, with no restart.

To build and test all the projects, run `./gradlew build`.
The build takes longer, because Gradle compiles and tests every project.

## What is in the build { #layout }

```text title="File tree"
xdl-sample-build/
├── build-logic/          # the declarative plugins of the build, as an included build
├── config/               # the shared Checkstyle rules
├── mobile/               # the Android app
├── server/               # the backend services
├── shared/               # libraries for the server and the clients
├── tools/                # internal tools
└── settings.gradle.xdl   # the settings file: plugins, projects, defaults, presets
```

Each project in `shared/`, `server/`, `mobile/` and `tools/` has one project file, `build.gradle.xdl`.
The settings file and the project files are all XDL configuration files.
The plugins in `build-logic/` contribute the schemas, and Gradle validates these files against them.

## A project file { #project-file }

A project file contains only data, in the concepts of the domain, and no [build logic](../../glossary/index.md#build-logic).
Project files of the same kind start with the same root, and the settings file contains the values that the projects share.
Gradle and your editor validate every value against the schemas of the plugins.

This is the project file of the `:shared:util` library:

```xdl title="shared/util/build.gradle.xdl"
javaLibrary {
  dependencies {
    api [
      "com.google.guava:guava:33.8.0-jre",
    ]
    implementation [
      "org.apache.commons:commons-text:1.15.0",
    ]
  }
  checkstyle {}
}
```

[View on GitHub](https://github.com/gradle/xdl-sample-build/blob/352225775a8b0b7344950f43e6a7dd1a8912b378/shared/util/build.gradle.xdl)

- `javaLibrary` is the [block name](../../glossary/index.md#block-name) of the [project root](../../glossary/index.md#root) `JavaLibrary`.
  The root is in the schema of the `local.jvm-ecosystem` plugin, whose reaction `JavaLibraryReaction` applies Gradle's `java-library` plugin.
- `dependencies` contains the dependencies in `api` and `implementation`, as in other Gradle builds.
- With `checkstyle {}`, you activate the Checkstyle [extension](../../glossary/index.md#extension).
  With an empty block, Gradle uses `config/checkstyle.xml` and the Checkstyle version from the settings defaults.

The file contains no Java version, no group and no version.
These values are set by the settings defaults: Java 17, `com.acme.store` and `1.0.0`.
Run *Show Effective Definition* in your editor, and the editor shows them in the [effective view](../../glossary/index.md#effective-view) of the file, with their [provenance](../../glossary/index.md#provenance).
See [Where values are set](../../tools/editors/features/index.md#where-values-are-set).

## From plugin to project { #plugin-to-project }

These are excerpts of [this release of Acme Store](https://github.com/gradle/xdl-sample-build/tree/v0.6.0), without their comments and imports, and without the package of the Java class.

> **Tip: Which files you change**
>
> As a [build author](../../glossary/index.md#build-author), you mostly change project files, such as `shared/util/build.gradle.xdl` below.
> You change the settings file when you add a project, a plugin or a [defaults rule](../../glossary/index.md#defaults-rule).
> [Plugin authors](../../glossary/index.md#plugin-author) write the other files once, for all the projects.

### What plugin authors write { #what-plugin-authors-write }

```xdls title="jvm-ecosystem.xdls (excerpt)"
package local.jvm

root JavaLibrary with JvmComponent &
  JvmLibraryComponent &
  HasJavaTarget &
  HasLibraryDependencies &
  HasGroupAndVersion &
  HasTesting &
  Defaults {
  javaLibrary {}
}

extension Checkstyle for JvmComponent {
  checkstyle {
    checkstyleVersion: String?
    configDirectory: String?
    configFile: String?
  }
}
```

```xdl title="local.jvm-ecosystem.xdl (excerpt)"
plugin {
  displayName "Acme Store JVM Ecosystem"
  description "Java applications and libraries"
  reactions [
    :local.jvm.JavaLibraryReaction,
    :local.jvm.CheckstyleReaction,
  ]
}
```

```java title="JavaLibraryReaction.java (excerpt)"
public class JavaLibraryReaction implements Reaction<JavaLibrary, Project> {

    @Override
    public void on(JavaLibrary data, Project context, ReactionScope scope) {
        context.getPluginManager().apply("java-library");
        JvmSupport.useJUnitJupiterByDefault(context);
    }
}
```

### What build authors write { #what-build-authors-write }

```xdl title="settings.gradle.xdl (excerpt)"
settings {
  pluginManagement {
    includedBuilds ["build-logic"]
  }
  plugins [
    { id "local.jvm-ecosystem" },
  ]
  defaults [
    HasJavaTarget { javaVersion 17 },
    HasGroupAndVersion {
      group "com.acme.store"
      version "1.0.0"
    },
    Checkstyle { checkstyleVersion "10.21.1" },
  ]
}
```

```xdl title="shared/util/build.gradle.xdl"
javaLibrary {
  dependencies {
    api [
      "com.google.guava:guava:33.8.0-jre",
    ]
    implementation [
      "org.apache.commons:commons-text:1.15.0",
    ]
  }
  checkstyle {}
}
```

Each block of the project file has its declaration in the plugin's schemas:

| In the sample | Kind | What it is |
| --- | --- | --- |
| `JavaLibrary`, as `javaLibrary { … }` | [Root](../../glossary/index.md#root) | The top-level block of a project file |
| `Checkstyle`, as `checkstyle {}` | [Extension](../../glossary/index.md#extension) | An optional block that you activate |
| `HasLibraryDependencies`, as `dependencies { … }` | [Trait](../../glossary/index.md#trait) | A label that a root carries, with the properties that it declares |

`local.jvm-ecosystem` is a plugin of this sample, in its `build-logic/` folder.
Its [plugin descriptor](../../glossary/index.md#plugin-descriptor) lists the [reactions](../../glossary/index.md#reaction) `JavaLibraryReaction` and `CheckstyleReaction`.
`JavaLibraryReaction` applies Gradle's `java-library` plugin, and `CheckstyleReaction` applies Gradle's `checkstyle` plugin.
There are no published declarative plugins for Java projects yet ([Roadmap](../../resources/roadmap/index.md#2027)).
The traits of the `with` clause of `JavaLibrary`, such as `HasLibraryDependencies` for `dependencies`, are declared in `common.xdls`, in the package `local.common` that `jvm-ecosystem.xdls` imports.

View [the schema](https://github.com/gradle/xdl-sample-build/blob/352225775a8b0b7344950f43e6a7dd1a8912b378/build-logic/jvm-ecosystem/src/main/xdl/jvm-ecosystem.xdls#L1-L115), [the plugin descriptor](https://github.com/gradle/xdl-sample-build/blob/352225775a8b0b7344950f43e6a7dd1a8912b378/build-logic/jvm-ecosystem/src/main/xdl/local.jvm-ecosystem.xdl#L1-L17), [the reaction](https://github.com/gradle/xdl-sample-build/blob/352225775a8b0b7344950f43e6a7dd1a8912b378/build-logic/jvm-ecosystem/src/main/java/local/jvm/JavaLibraryReaction.java#L12-L19) and [the settings file](https://github.com/gradle/xdl-sample-build/blob/352225775a8b0b7344950f43e6a7dd1a8912b378/settings.gradle.xdl#L1-L76) on GitHub.

## Settings file { #settings }

You set up the build in the settings file.
There, you declare the plugins, include the projects, and write the defaults rules and the presets of the build.

```xdl title="settings.gradle.xdl"
settings {
  pluginManagement {
    includedBuilds ["build-logic"]
    repositories [
      :gradlePluginPortal,
      :mavenCentral,
      "https://dl.google.com/dl/android/maven2/",
    ]
  }
  plugins [
    { id "org.gradle.toolchains.foojay-resolver-convention" version "1.0.0" },
    { id "local.jvm-ecosystem" },
    { id "local.kmp-ecosystem" },
    { id "local.android-ecosystem" },
  ]
  dependencyResolutionManagement {
    repositories [
      :mavenCentral,
      "https://dl.google.com/dl/android/maven2/",
    ]
  }
  rootProject { name "acme-store" }
  include [
    ":shared:model",
    ":shared:money",
    ":shared:api-contract",
    ":shared:util",
    ":shared:logging",
    ":server:platform:persistence",
    ":server:platform:messaging",
    ":server:platform:security",
    ":server:catalog-service",
    ":server:order-service",
    ":server:payment-service",
    ":server:inventory-service",
    ":server:gateway",
    ":server:search",
    ":mobile:app",
    ":mobile:design-system",
    ":mobile:feature:catalog",
    ":mobile:feature:checkout",
    ":mobile:data",
    ":mobile:network",
    ":mobile:app-test",
    ":tools:admin-cli",
    ":tools:load-generator",
  ]
  defaults [
    HasJavaTarget { javaVersion 17 },
    HasGroupAndVersion {
      group "com.acme.store"
      version "1.0.0"
    },
    AndroidSoftware {
      jdkVersion 17
      compileSdk 36
      minSdk 24
      testing { failOnNoDiscoveredTests false }
    },
    Checkstyle { checkstyleVersion "10.21.1" },
  ]
  presets [
    composeFeature: androidLibrary {
      compose {}
      dependencies {
        implementation [
          "androidx.compose.ui:ui",
          "androidx.compose.material3:material3",
        ]
      }
    },
    jupiterSuite: JvmTestSuite {
      junitJupiterVersion "5.11.4"
    },
  ]
}
```

[View on GitHub](https://github.com/gradle/xdl-sample-build/blob/352225775a8b0b7344950f43e6a7dd1a8912b378/settings.gradle.xdl)

### Plugins { #plugins }

With `plugins`, you declare the three declarative plugins of the build: `local.jvm-ecosystem`, `local.kmp-ecosystem` and `local.android-ecosystem`.
With `pluginManagement`, Gradle finds them in the included build `build-logic`.
The `local.` prefix means that these plugins belong to this build.
They are not published.

> **Note: No plugins block in a project file**
>
> You declare plugins only in the settings file, and a project file cannot have a `plugins` block.
> Gradle applies these plugins to the whole build, and validates every project file against their schemas.
> See [Can I declare a plugin, or configure other projects, in a project file?](../../resources/faq/index.md#project-files)

In a build script in Kotlin or Groovy, you apply a plugin to a project, and the plugin runs its code on it.
In XDL, you declare a plugin once, in the settings file, and every project file can use what its schemas declare:

- **Roots**, such as `JavaLibrary`, `KotlinJvmApplication` or `AndroidApplication`, are [project roots](../../glossary/index.md#root), the kinds of project files of the build.
  A project file starts with the [block name](../../glossary/index.md#block-name) of one root, such as `javaLibrary`.
- **Traits** are groups of properties that roots share, such as `HasJavaTarget` for the Java version.
- **Extensions** are optional blocks, such as `checkstyle`, `compose` or `hilt`.
  You activate an extension in a project file when you write its block.

The reactions of each plugin then configure the projects with the values of their project files.

### Projects { #projects }

`dependencyResolutionManagement`, `rootProject` and `include` have the same function as in the other DSLs of Gradle.

### Defaults { #defaults }

With `defaults`, you set values for all projects that match a rule.
The [head](../../language/defaults/index.md#heads) of each rule names a trait or an extension of the plugin schemas:

| Rule | Matches | Values |
| --- | --- | --- |
| `HasJavaTarget` | each project whose root carries the `HasJavaTarget` trait | Java 17 |
| `HasGroupAndVersion` | each project whose root carries the `HasGroupAndVersion` trait | the group `com.acme.store` and the version `1.0.0` |
| `AndroidSoftware` | each project whose root carries the `AndroidSoftware` trait: the Android app and libraries | the JDK version, the SDK levels, and a test setting |
| `Checkstyle` | each project where you activate the `checkstyle` extension | the Checkstyle version |

When you write a rule for an extension, you do not activate the extension.
Gradle sets the values of the rule only in the projects where you activate the extension.

Defaults come in [layers](../../language/defaults/index.md#layers).
The settings defaults are in the settings layer.
A value in a project file is in the highest layer, so it always takes precedence over a default.

### Presets { #presets }

A [preset](../../glossary/index.md#preset) is a defaults rule with a name, which you write in `presets`.
To use a preset in a project, you write its name in place of a block name.
The build has two presets, `composeFeature` and `jupiterSuite`.

`composeFeature` has the root `AndroidLibrary` as its head, and its [body](../../language/defaults/index.md#rule-bodies) contains the `compose` extension and two Compose dependencies.
The project files of the feature projects in `mobile/feature/` start with `composeFeature` in place of `androidLibrary`.
These are the `composeFeature` preset in the settings file, and the project file of `:mobile:feature:catalog`:

```xdl title="settings.gradle.xdl (excerpt)"
settings {
  presets [
    composeFeature: androidLibrary {
      compose {}
      dependencies {
        implementation [
          "androidx.compose.ui:ui",
          "androidx.compose.material3:material3",
        ]
      }
    },
  ]
}
```

```xdl title="mobile/feature/catalog/build.gradle.xdl"
composeFeature {
  namespace "com.acme.store.mobile.feature.catalog"
  dependencies {
    implementation [
      { project ":mobile:design-system" },
      { project ":mobile:data" },
      { project ":mobile:network" },
    ]
  }
}
```

View [the settings file](https://github.com/gradle/xdl-sample-build/blob/352225775a8b0b7344950f43e6a7dd1a8912b378/settings.gradle.xdl#L1-L76) and [the project file](https://github.com/gradle/xdl-sample-build/blob/352225775a8b0b7344950f43e6a7dd1a8912b378/mobile/feature/catalog/build.gradle.xdl) on GitHub.

`jupiterSuite` is a test suite on JUnit Jupiter 5.11.4.
In the project files of the Kotlin services in `server/`, the `test` suite starts with `jupiterSuite`.

## Where to go next { #where-next }

- [Create new builds](../new-builds/index.md): start a new build with `gradle init`.
- [Where values are set](../../tools/editors/features/index.md#where-values-are-set): the provenance of each value of a project file, in your editor.
- [Configure a Gradle build](../../gradle/builds/index.md): the settings file, the layers of defaults, presets, and provenance.
- [Write declarative plugins](../../gradle/plugins/index.md): what is inside `build-logic/`.
- [Language basics](../../language/basics/index.md): the two languages of XDL, without Gradle.
