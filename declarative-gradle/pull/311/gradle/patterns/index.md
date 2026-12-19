# Patterns for declarative plugins

This page contains patterns for common questions about the schema and the [reactions](../../glossary/index.md#reaction) of a [declarative plugin](../../glossary/index.md#declarative-plugin):

- [One-off build logic](#one-off): a few lines of logic for a project, such as a task.
- [Named elements](#named-elements): a group of elements that each have a name, such as source sets.
- [Values from the environment](#environment): a value that depends on the machine, on CI or on the command line.

Each pattern has a separate sample, a complete build with an `app` project and an included build, `build-logic`, that contains the plugin.

## One-off build logic { #one-off }

[Download sample](../../samples/one-off.zip)

You have a few lines of [build logic](../../glossary/index.md#build-logic), such as the registration of a task, that you would write in a build script.
Put the logic in a reaction of a declarative plugin of your build, as any other build logic.

The one-off sample has a greeting plugin, whose reaction registers a `greet` task in `app`:

```xdls title="build-logic/src/main/xdl/greeting.xdls"
package com.example.greeting

/// The project-level root of the greeting plugin.
root GreetingApp {
  greetingApp {
    /// Who to greet.
    recipient: String
    /// The greeting word.
    greeting: String = "Hello"
  }
}
```

```xdl title="app/build.gradle.xdl"
greetingApp {
  recipient "world"
}
```

[Open in playground](../../playground/#p1.XY4xDsIwDEU75xRf2Ul3JAYm2KnEXKUmDaR1FKWAhHpXjkLakgox-r9nfxdF8fa1vtWGoLlT9Kw770iZQBRtb4QoyxJVS_CBr6TjxtGdHAJzBF8QE8kuvBuM7ZWY4eGb7r3HS2C18gxMl88tI_IC1ZwG0tZb6uMWpximF7Jb_XY9ODTLQo6yjx3kkZxjmfAoRvHfvDZApiuukcn5AA.Z3JhZGxlL3BhdHRlcm5zLyNvbmUtb2Zm)

Now you add one-off build logic to this build, a `farewell` task in `app`.
Gradle runs a reaction for each value of the [schema type](../../glossary/index.md#schema-type) that you bind it to.
Such a value can be a [root](../../glossary/index.md#root), or an [extension](../../glossary/index.md#extension) that you activate in a project file.
You write the logic in a new reaction, bound to an extension that you declare in the schema and activate in `app`:

1. In the schema of the plugin, declare an extension for the logic.
   An extension with no property is valid.

   ```xdls title="build-logic/src/main/xdl/greeting.xdls (excerpt)" hl_lines="1-3"
   extension Farewell for GreetingApp {
     farewell {}
   }
   ```
2. In IntelliJ IDEA, VS Code or Emacs, run the code action [*Add Reaction*](../../tools/editors/features/index.md#plugin-actions) on the extension.
   The editor writes the class of the reaction, and adds the class to the `reactions` list of the [plugin descriptor](../../glossary/index.md#plugin-descriptor):

   ```xdl title="build-logic/src/main/xdl/com.example.greeting.xdl" hl_lines="6"
   plugin {
     displayName "Greeting"
     description "Adds a greeting to your build."
     reactions [
       :com.example.greeting.GreetingReaction,
       :com.example.greeting.FarewellReaction,
     ]
   }
   ```
3. In the body of the reaction, register the task:

   ```java title="build-logic/src/main/java/com/example/greeting/FarewellReaction.java (excerpt)" hl_lines="4-5"
   public class FarewellReaction implements Reaction<Farewell, Project> {
       @Override
       public void on(Farewell data, Project context, ReactionScope scope) {
           context.getTasks().register("farewell",
                   task -> task.doLast(t -> System.out.println("Goodbye!")));
       }
   }
   ```
4. In the project file of `app`, activate the extension with one line:

   ```xdl title="app/build.gradle.xdl" hl_lines="3"
   greetingApp {
     recipient "world"
     farewell {}
   }
   ```

For logic that stays in one project, an extension is more work than a few lines in a build script.
To use the logic in more projects, you add the same line to each of their project files, with completion, validation and provenance.

Run the two tasks of `app`:

```bash title="Terminal"
./gradlew -q :app:greet :app:farewell
```

Gradle prints the greeting, then the farewell:

```text title="Output"
Hello, world!
Goodbye!
```

## Named elements { #named-elements }

[Download sample](../../samples/named-elements.zip)

A project has several elements of one kind, each with a name, such as the source sets or the test suites of a Java project.

Declare a [map](../../language/types/index.md#maps) keyed by the name, with [records](../../language/types/index.md#records) as values.
In a project file, you write each element under its name, as an entry of the map.
Bind the reaction to the root or the record that declares the map, so that the reaction reads each name with its value.
When the elements differ, the values of the map can be a [union type](../../language/types/index.md#unions) of records.

In the named-elements sample, the value of `greetings` is a map of the greetings of `app`, by name:

```xdls title="build-logic/src/main/xdl/greeting.xdls"
package com.example.greeting

/// A greeting of the project.
record Greeting {
  /// The greeting word.
  word: String
}

/// The project-level root of the greeting plugin.
root GreetingApp {
  greetingApp {
    /// Who to greet.
    recipient: String
    /// The greetings, by name. The plugin
    /// registers a task `greet<Name>` for each.
    greetings: [String: Greeting]
  }
}
```

```xdl title="app/build.gradle.xdl"
greetingApp {
  recipient "world"
  greetings [
    english: { word "Hello" },
    french: { word "Bonjour" },
  ]
}
```

[Open in playground](../../playground/#p1.XZA_b8MgFMTT1Z_i5Dm1d6uqlC7N1KWROkSRQp1nTIIBAekfRZb60YuhplEmBHfvfsdbLO5-DGtPjBNaPVT0xQYjqeKWyAvFi6Kua6ww36E7-J5grD5S66vCUqvtAc-zfimAaWQTTHnoM1iqIExng1dvp-QxZW_-0-4lfZCE1drPnBxh5JkLFXiTONNWxkQgv7mnCm-9htdJrOJrKCuMIOVzidl7Xdct8f4NxQaqUruIzlZLXDhP1oHBM3fCPg4-vISBxz06bUGs7RMxZzbYJmST2--CYwxruG2fW6IMC5OH8uqHDtuYS4pL4foGl7hUlGuSUpcYl1HuLKn2Sn3S6qjP9k_fBegv.Z3JhZGxlL3BhdHRlcm5zLyNuYW1lZC1lbGVtZW50cw)

The reaction registers a task for each name, as Gradle does for each source set:

```java title="build-logic/src/main/java/com/example/greeting/GreetingReaction.java (excerpt)"
public class GreetingReaction implements Reaction<GreetingApp, Project> {
    @Override
    public void on(GreetingApp data, Project context, ReactionScope scope) {
        data.greetings().get().forEach((name, greeting) -> {
            String task = "greet" + Character.toUpperCase(name.charAt(0)) + name.substring(1);
            Provider<String> message = greeting.word().zip(data.recipient(),
                    (word, recipient) -> word + ", " + recipient + "!");
            context.getTasks().register(task, t -> t.doLast(a -> System.out.println(message.get())));
        });
    }
}
```

Run the task of each greeting:

```bash title="Terminal"
./gradlew -q :app:greetEnglish :app:greetFrench
```

Gradle prints the two greetings:

```text title="Output"
Hello, world!
Bonjour, world!
```

## Values from the environment { #environment }

[Download sample](../../samples/environment.zip)

A value depends on the machine, on CI or on an option of the command line, such as a version that CI sets.

A project file has no expressions, so Gradle reads the same values from it on every machine.
Put the logic in a reaction, which reads the environment with the Gradle API, as any plugin does:

- environment variables, such as `CI`;
- system properties, such as `os.name`;
- Gradle properties, from `gradle.properties` or a `-P` option.

In the schema, model the choice with a [union type](../../language/types/index.md#unions) of a string and a [symbol](../../glossary/index.md#symbol).
The symbol `:env` stands for the environment, and a string is the value itself.
With a [refinement](../../language/types/index.md#refinements), `:env` is the only symbol of the type, so the evaluator rejects a mistyped symbol.
Explain both cases in the [doc comment](../../language/basics/index.md#comments) of the property, because your editor shows the doc comment where you write the value.

In the environment sample, `greeting` has the default `:env`, and `app/build.gradle.xdl` contains no word:

```xdls title="build-logic/src/main/xdl/greeting.xdls"
package com.example.greeting

/// Where the plugin reads a value.
type Source = Symbol where it in [:env]

/// A greeting word, or where the plugin reads it.
type GreetingWord = String | Source

/// The project-level root of the greeting plugin.
root GreetingApp {
  greetingApp {
    /// Who to greet.
    recipient: String
    /// The greeting word. With `:env`, the
    /// default, the plugin reads the Gradle
    /// property `greeting.word`, else the system
    /// property `greeting.word`, else the
    /// environment variable `GREETING_WORD`. A
    /// string is the word itself.
    greeting: GreetingWord = :env
  }
}
```

```xdl title="app/build.gradle.xdl"
greetingApp {
  recipient "world"
}
```

[Open in playground](../../playground/#p1.lZExT8MwEIURo3_FqXNx90oMlagiFpDaShkQIm5yTQ1ObDmXlAj637HjxKB2Yozz3vfu3t3c3HZG5B-iRMh1xfFTVEYhLy0iybpkbLFYQHpEi0BHBKPaUtZgURQNCOiEapEz6g3CVrc2R7iHbV_ttYLTYJIETv-yxLp7DbAVTHA4aVvMQdtRexUgaWQnoyN1Bp9A1tu_x8zA3Xm31e-Y053CDhVYrQn0YeDGzBDA2fBz4q6MgS8GUTV9A4T1NZAOP_nwajGXRmJNy3GWqN39zfL7cUglHSHzDWRzP0vUFngQraL59eL-IbGiUL9it5pBSz1kE557vEOiakJ3Td8QVv9wRKmbTVpdV24jd1MrxV4hZMlmvd49PiVv6fPmIeOwivomHECGST3V3apBdQj1THnLy8P5EpzizM7ssupYKcwcTxUzp_kB.Z3JhZGxlL3BhdHRlcm5zLyNlbnZpcm9ubWVudA)

In `greeter/build.gradle.xdl`, you write the word:

```xdl title="greeter/build.gradle.xdl"
greetingApp {
  recipient "world"
  greeting "Hello"
}
```

With `:env`, the reaction reads the Gradle property `greeting.word`, else the system property of the same name, else the environment variable `GREETING_WORD`:

```java title="build-logic/src/main/java/com/example/greeting/GreetingReaction.java (excerpt)"
public class GreetingReaction implements Reaction<GreetingApp, Project> {
    @Override
    public void on(GreetingApp data, Project context, ReactionScope scope) {
        ProviderFactory providers = context.getProviders();
        Provider<String> fromEnvironment = providers.gradleProperty("greeting.word")
                .orElse(providers.systemProperty("greeting.word"))
                .orElse(providers.environmentVariable("GREETING_WORD"));
        Provider<String> word = data.greeting().flatMap(greeting -> switch (greeting) {
            case GreetingWord.StringValue string -> providers.provider(string::value);
            case Source source -> fromEnvironment;
        });
        Provider<String> message = word.zip(data.recipient(),
                (greeting, recipient) -> greeting + ", " + recipient + "!");
        context.getTasks().register("greet", task -> task.doLast(t -> System.out.println(message.get())));
    }
}
```

Run the two `greet` tasks with the Gradle property:

```bash title="Terminal"
./gradlew -q -Pgreeting.word=Hi :app:greet :greeter:greet
```

The task of `app` prints the word of the property, and the task of `greeter` prints the word of its project file:

```text title="Output"
Hi, world!
Hello, world!
```
