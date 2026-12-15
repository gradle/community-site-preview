# Create new builds

`gradle init` creates a new Gradle build with XDL files.
It can create two kinds of builds:

- a starter build, with a [declarative plugin](../../glossary/index.md#declarative-plugin) in `build-logic/` and an `app` project that uses it;
- a declarative plugin project, with its [reaction](../../glossary/index.md#reaction) in Java or in Kotlin.

For other build types, such as `application` or `groovy-gradle-plugin`, `init` refuses `--dsl xdl`.
There are no published declarative plugins for Java, Kotlin or Android projects.
See [Project status](../../resources/status/index.md#works).
You cannot write a reaction in Groovy.

The generated files are a small part of the greeting sample, the example of [Configure a Gradle build](../../gradle/builds/index.md) and [Write declarative plugins](../../gradle/plugins/index.md).
They have the same names, so the examples on these pages fit the generated build.

## What you need { #what-you-need }

You need Java 17 or later to run Gradle, and the `curl` and `unzip` commands.
You need no Gradle installation.
`init` must run with a Gradle version that includes XDL, so you download such a version on this page.

### Get a Gradle version that includes XDL { #get-gradle }

> **Tip: Already have a Gradle version that includes XDL?**
>
> If Gradle prints a version that includes XDL when you run `gradle --version`, skip this section.

Download the newest Gradle version that includes XDL, and unzip it in a folder of your choice:

```bash title="Terminal"
curl -fLO https://services.gradle.org/distributions-snapshots/gradle-9.10.0-20261215031629+0000-bin.zip
unzip -q gradle-9.10.0-20261215031629+0000-bin.zip
export PATH="$PWD/gradle-9.10.0-20261215031629+0000/bin:$PATH"
```

With the last command, you put the `bin` folder of this Gradle installation first on your `PATH`, for this terminal only.
Run the commands of this page in the same terminal.

Without `curl` and `unzip`, download the distribution with this button, and unzip it in a folder of your choice:

[Download Gradle 9.10.0-20261215031629+0000](https://services.gradle.org/distributions-snapshots/gradle-9.10.0-20261215031629+0000-bin.zip)

Then add its `bin` folder to your `PATH`.

## Create a starter build { #starter-build }

1. Create an empty folder, and run `init` in it:

   ```bash title="Terminal"
   mkdir greeting-demo
   cd greeting-demo
   gradle init --type basic --dsl xdl
   ```

   `init` asks some questions, such as the project name.
   To keep the default answers, press Enter.
   Then `init` writes the build, and prints the warning `XDL is an experimental feature.`
   The wrapper of the new build names the Gradle version that ran `init`, so `./gradlew` runs this version from now on.
2. Run the `greet` task of the `app` project:

   ```bash title="Terminal"
   ./gradlew -q :app:greet
   ```

   The first run takes longer than the next runs, because Gradle compiles the plugin in `build-logic/`.
   The task prints a greeting:

   ```text title="Output"
   Hello, world!
   ```

   The word `Hello` is the [schema default](../../glossary/index.md#schema-default) of the `greeting` property, in the schema of the plugin.
   To change it, add `greeting "Hi"` in the `greetingApp` block of `app/build.gradle.xdl`:

   ```xdl title="app/build.gradle.xdl (excerpt)" hl_lines="3"
   greetingApp {
     recipient "world"
     greeting "Hi"
   }
   ```

   Run the task again:

   ```bash title="Terminal"
   ./gradlew -q :app:greet
   ```

   The task prints the new greeting:

   ```text title="Output"
   Hi, world!
   ```
3. Write the schema universes of the build for your editor:

   ```bash title="Terminal"
   export PATH="$(./gradlew --quiet --print-tools-path)/bin:$PATH"

   xdl-gradle-sync sync .
   ```

   [xdl-gradle-sync](../../tools/xdl-gradle-sync/index.md) provides the [schema universes](../../glossary/index.md#schema-universe) of the build to your editor.
   For the details, see [In your editor](../../gradle/integration/index.md#editor).
   On its last line, `xdl-gradle-sync` names the file that it wrote:

   ```text title="Output"
   wrote ./.gradle/xdl/lsp/multiverse-v1.manifest (3 universes across 2 builds, 1 schema projects)
   ```

   Without this step, your editor reports errors in the build files, because the [language server](../../glossary/index.md#language-server) does not have the schema universes of the build.
   Run the [sync](../../glossary/index.md#sync) again when you change the plugins of the build.
   For all the cases, see [When to re-sync](../../tools/xdl-gradle-sync/index.md#when-to-re-sync).
4. Open the build in your editor:

   1. Install the editor package for [IntelliJ IDEA](../../tools/editors/intellij/index.md), [VS Code](../../tools/editors/vscode/index.md), [Neovim](../../tools/editors/neovim/index.md) or [Emacs](../../tools/editors/emacs/index.md).
   2. Open the `greeting-demo` folder.
      In IntelliJ IDEA, add an empty `settings.gradle` file to the folder, as in [Import a build](../../tools/editors/intellij/index.md#import), then use File | Open.
      In VS Code, run `code .` from the folder.
      In Neovim or Emacs, open a file of the build.
   3. Open `app/build.gradle.xdl`.
      The editor shows no diagnostics.
      Hover `recipient`, and the editor shows its kind and its qualified name in a tooltip.

   When the editor was open during the sync, the server loads the new schemas within 5 seconds, with no restart.

You can also run `init` with no options.
Then select the type "Basic (build structure only)" and the build script DSL "XDL".

### What is in the starter build { #starter-layout }

```text title="File tree"
greeting-demo/
├── app/
│   └── build.gradle.xdl                   # configures greetingApp
├── build-logic/                           # the com.example.greeting plugin, as an included build
│   ├── src/main/
│   │   ├── java/com/example/greeting/
│   │   │   └── GreetingReaction.java      # the reaction
│   │   └── xdl/
│   │       ├── com.example.greeting.xdl   # the plugin descriptor
│   │       └── demo-plugin.xdls           # the schema of the plugin
│   ├── build.gradle.xdl
│   └── settings.gradle.xdl
├── gradle/wrapper/
├── gradle.properties
├── gradlew
├── gradlew.bat
└── settings.gradle.xdl                    # applies the plugin, includes the project
```

> **Tip: A run, step by step**
>
> For what Gradle does with these files when you run `greet`, see [A run of the starter build](../../gradle/integration/index.md#starter-run).

### Add to the starter build { #add-to-starter }

The starter build has the names of the greeting sample, so the snippets of the reference pages fit it.
Add to it in this order, because the later snippets contain the properties that you add in the first step:

1. Add properties, such as `tags` or `letterCase`, to the schema of the plugin, and read them in the reaction.
   See [The schema](../../gradle/plugins/index.md#the-schema) and [Reactions](../../gradle/plugins/index.md#reactions).
2. Give a value to all the projects, in the `defaults` of the settings file.
   See [Defaults and their layers](../../gradle/builds/index.md#defaults-and-their-layers).
3. Ship defaults and a [preset](../../glossary/index.md#preset), such as `friendlyGreeting`, in the [plugin descriptor](../../glossary/index.md#plugin-descriptor).
   See [Shipping defaults and presets](../../gradle/plugins/index.md#defaults-and-presets).
   Then use the preset in a project file.
   See [Presets](../../gradle/builds/index.md#presets).

## Create a plugin project { #plugin-project }

In a plugin project, Gradle builds a declarative plugin, as in `build-logic/` of the starter build above.
`init` creates the same plugin, `com.example.greeting`, as a build of its own, which other builds can use.

1. Create an empty folder, and run `init` in it with the language of the reaction:

   **Tab: Java**

   ```bash title="Terminal"
   mkdir greeting-plugin
   cd greeting-plugin
   gradle init --type java-gradle-plugin --dsl xdl
   ```

   **Tab: Kotlin**

   ```bash title="Terminal"
   mkdir greeting-plugin
   cd greeting-plugin
   gradle init --type kotlin-gradle-plugin --dsl xdl
   ```
2. Build the plugin:

   ```bash title="Terminal"
   ./gradlew build
   ```

   Gradle builds the jar of the plugin, `build/libs/greeting-plugin.jar`.
   Gradle prints the result of the build:

   ```text title="Output"
   BUILD SUCCESSFUL in 2s
   ```

The project file has only a project [root](../../glossary/index.md#root), `declarativePlugins {}` for Java or `declarativePluginsKotlin {}` for Kotlin.
The schema, the plugin descriptor and the reaction are in `src/main/`, as in the `build-logic/` folder of the starter build.
For Kotlin, the settings file also has the declarations of the Kotlin toolchain for the build classpath, and of Maven Central for the Kotlin artifacts.

These project roots have no test setup, so `init` creates no tests.
For these project roots, see [The plugin project's build](../../gradle/plugins/index.md#build-setup).

## Where to go next { #where-next }

- [Where values come from](../../tools/editors/features/index.md#where-values-come-from): the provenance of each value of a build file, in your editor.
- [Configure a Gradle build](../../gradle/builds/index.md): the settings file, the project files, and the layers of defaults.
- [Write declarative plugins](../../gradle/plugins/index.md): change the schema and the reaction of the plugin.
- [Explore a sample build](../sample-build/index.md): a larger build that is configured fully in XDL.
