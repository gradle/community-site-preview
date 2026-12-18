# Performance

A build file in XDL is data.
Gradle parses it and evaluates it, and compiles no script for it.
Without a script to compile, Gradle configures a build with XDL fast, also on a fresh checkout and after an [ABI change](../../glossary/index.md#abi-change) to [build logic](../../glossary/index.md#build-logic).
In these two cases, Gradle cannot reuse an entry of the [Configuration Cache](../integration/index.md#configuration-cache).

**13x** faster on first use than the same build in the Kotlin DSL

**12x** shorter wait than with the Kotlin DSL before your IDE assists in the build files of a fresh checkout

**8.3x** faster after an ABI change to build logic than the same build in the Kotlin DSL

**2.6%** of the CPU samples of a build with a new daemon are in the XDL implementation

## Numbers { #numbers }

In the chart, you see the time that Gradle takes to configure one build, written in three languages.
A shorter bar means that Gradle configures the build faster.

| Scenario | Kotlin DSL | Groovy DSL | XDL |
| --- | --- | --- | --- |
| First use | 6 min 42 s | 5 min 4 s | 30.6 s |
| Build logic change | 3 min 32 s | 3 min 28 s | 25.6 s |
| Build logic change, Isolated Projects | 3 min 30 s | 1 min 0 s | 30.0 s |
| Compiled scripts in the cache | 42.0 s | 45.4 s | 24.6 s |
| Warm daemon, Isolated Projects | 20.0 s | 20.6 s | 21.1 s |

The test build has 8,190 projects.
The build has one copy in each language, with the same 6,237 include entries, the same 81,496 project dependencies and the same 24,570 tasks.
The copies differ only in their language.

## Why Gradle configures a build with XDL faster { #why }

- With the Kotlin DSL and the Groovy DSL, Gradle compiles a script for each project.
  With XDL, it compiles none.
  On first use, Gradle compiles the scripts of all the projects.
  After an ABI change to a class of the build logic, the compiled scripts are invalid, so Gradle compiles them again.
- Gradle parses and evaluates XDL quickly.
  In a build with a new daemon, 2.6% of the CPU samples are in the XDL implementation, and 0.15% are in the lexers and the parsers.
- With a warm daemon and [Isolated Projects](../integration/index.md#configuration-cache), Gradle takes almost the same time with the three languages.
  Gradle then spends most of the time on work that it does for every build.
- Your editor validates a build file as you type, with no Gradle process.
  See [xdl-lsp](../../tools/xdl-lsp/index.md).

## In your IDE { #ide-sync }

Before an IDE, such as IntelliJ IDEA, assists you in the build files, it requires data about the build from Gradle.

With the Kotlin DSL, the IDE requires the model of the scripts, which Gradle gives after it compiles the scripts.
With XDL, the IDE requires only the schemas of the build.
It gets them from a run of [`xdl-gradle-sync`](../../tools/xdl-gradle-sync/index.md).
The other [supported editors](../../tools/editors/features/index.md) use the same schemas.

| Scenario | Kotlin DSL | XDL |
| --- | --- | --- |
| Fresh checkout | 3 min 20 s | 16.6 s |
| Warm daemon | 4.9 s | 4.0 s |

In the chart, you see how long this step takes on the test build, with [Isolated Projects](../integration/index.md#configuration-cache) on.
For the Kotlin DSL, the bar is the model of the scripts alone.
An IDE gets this model while it imports the build, so you wait at least this long.
The Groovy DSL has no bar: Gradle has no model with the plugins of the build for its scripts.
With the Groovy DSL, the IDE gets the data that it requires for the build files only from the import of the whole build.
On a fresh checkout of the test build, this import takes 5 min 49 s.

- **On a fresh checkout, the step is much shorter with XDL.**
  It takes 16.6 s.
  With the Kotlin DSL, it takes 3 min 20 s, because Gradle first compiles the script of every project.
- **With a warm daemon, the step takes about the same time with XDL and with the Kotlin DSL.**
  After a Configuration Cache miss, it takes 4.0 s with XDL, and 4.9 s with the Kotlin DSL.
  The compiled scripts of the Kotlin DSL are then in the cache.
- **After an edit of a value or of the schema of a plugin, the step is not required again with XDL.**
  It is required again only in the cases of [When to re-sync](../../tools/xdl-gradle-sync/index.md#when-to-re-sync), such as a new plugin in the settings file.

## Method of measurement { #method }

- For the configuration of the build, each run is a build of `classes --dry-run`, so Gradle configures the build and runs no task.
- For the step in your IDE, each run for XDL is `xdl-gradle-sync sync` on the copy of the test build in XDL.
  Each run for the Kotlin DSL is a fetch of the model `KotlinDslScriptsModel` through the Tooling API.
  For the import of the build with the Groovy DSL, the run is a fetch of the model `IdeaProject` through the Tooling API.
  No IDE runs.
  These runs have Isolated Projects on.
  A run on a fresh checkout starts with a fresh Gradle user home, a cold daemon and no compiled build logic.
  A run with a warm daemon starts with no entry of the Configuration Cache.
- Gradle 9.10.0-milestone-2 runs from an installed distribution, so no time includes its download.
  For the script compilation of the Kotlin DSL in this version, see [What Gradle 9.x did for the Kotlin DSL](https://blog.gradle.org/what-gradle-9x-did-for-the-kotlin-dsl), on the Gradle blog.
- Gradle starts a new daemon for each run, except in the scenarios with a warm daemon.
- Gradle runs with a heap of 6 GiB and 8 workers, on a machine with no other load.
  For `xdl-gradle-sync`, Gradle chooses the number of workers.
- Each number is the median of 3 to 10 runs.
- The test builds are in the [benchmark repository](https://github.com/gradle/bt-performance-templates).
  The Gradle Profiler scenarios and the script that runs them are in [`perf/gradle-configuration/` of gradle/xdl](https://github.com/gradle/xdl/tree/main/perf/gradle-configuration).
