
In this project the Gradle Build System is used together with the 
[Gradle Kotlin DSL](https://kotlinlang.org/docs/gradle.html) to compile the Kotlin source code.
This Chapter covers how to perform the main tasks in the context of this project.

## Gradle Setup

This project consists out of a _root-project_ called `deer-prototype` and it's _submodules_.
Every bigger artifact of the project will be a submodule.
For now there is only the `wallet` module but modules for the backends of the different actors and their GUIs will follow.
(A _feature-based modularization_ of the project - as proposed [here](https://developer.android.com/topic/modularization) - 
could be considered but seems out of scope for a prototype)

### Root Project

The Gradle files for the root-project are located in the root directory.

`gradle.properties` is config file for basic and general Gradle and compiler settings. 
For most of the coding tasks it shouldn't be necessary to make changes in this file.

The same holds for `settings.gradle.kts`. 
In this file the repositories for plugins and external dependencies are defined. 
But also the submodules of the root-project are listed here. 
**To add a new module to the project** it should be enough to append `include(":module-name")` to the end of the file
and create a new directory with the module name that contains a `build.gradle.kts`.

The most important Gradle file in the root-project, that also may be involved in tasks frequently, is the 
`build.gradles.kts` file.
In this file the project-wide plugin and dependency import take place. **Plugins (or dependencies) that should be used from every module are supposed to
be defined here first.** 

<figure>

  ```
  /
  ├─ ...
  │
  ├─ wallet/
  │  ├─ src/
  │  │  
  │  └── build.gradle.kts
  │
  ├─ build.gradle.kts
  ├─ gradle.properties
  └── settings.gradle.kts
  ```
  <figcaption>
  
  ###### Figure 1: (Gradle specific) tree structure of the root project
  </figcaption>
</figure>

### Modules

Each directory that represents a module must contain its own `build.gradle.kts`.
In this file the plugins and dependencies used in this module are imported. If it's a Plugin that is already defined in the root project,
you should import it without specifying the plugin version.

<figure>

  ```
  module-name/
  ├─ src/
  │  ├─ commonMain/
  │  ├─ commonTest/
  │  ├─ jsMain/
  │  ├─ jsTest/
  │  └── ...
  └── build.gradle.kts
  ```
  <figcaption>

  ###### Figure 2: (Gradle specific) tree structure of a module 
  </figcaption>
</figure>

In case of a kotlin multiplatform project like this one the `build.gradle.kts` contains also the platform-specific
compile options and dependencies. 

For this reason these files will contain a `kotlin` block that defines the target platforms (e.g. `js`, `jvm` or `native`) 
of this module together with its compile- and test-options.

Together with the target platform's source sets and their dependencies for each target must be defined. 
As long as your source directories share the same name as the (predefined) Gradle syntax (`<target>Main` and `<target>Test`)
there is no need to specify the source paths.

For additional information consider the [Kotlin Documentation for the Multiplatform DSL](https://kotlinlang.org/docs/multiplatform-dsl-reference.html).

<figure>

  ```gradle
  /* ... */
  
  plugins {
    /* ... */
  }
  
  kotlin {
    js(IR) {
      testTask { }
      binaries.executable()
    }
    
    /* ... */
    
    sourceSets{
      commonMain.dependencies { /* ... */ }
      commonTest.dependencies { /* ... */ }
      jsMain.dependencies { /* ... */ }
      jsTest.dependencies { /* ... */ }
      /* ... */
    }
  }
  
  /* ... */
  ```
  <figcaption>
  
  ###### Figure 3: Example of a `build.gradle.kts` file for a module
  </figcaption>
</figure>

## Manage Dependencies 

If an additional plugin or dependency is needed during development, four steps are required.

1. (If all modules should use the same version of this Plugin) add the plugin and its version to the `build.gradle.kts` of the **root project**
2. Add the plugin to your modules `build.gradle.kts`
3. Add the dependency to the according source set (see [Fig. 3](#figure-3-example-of-a-buildgradlekts-file-for-a-module))
4. Reload the Gradle project inorder to download the plugin or dependency

For additional information consider the [Kotlin Documentation](https://kotlinlang.org/docs/multiplatform-add-dependencies.html).


**In case your dependency is a npm-package** consider these two links:
- [Use dependencies from npm](https://kotlinlang.org/docs/using-packages-from-npm.html)
- [Import JS Module in Kotlin](https://kotlinlang.org/docs/js-modules.html#jsmodule-annotation)

## Test

To run all unittests defined in your module or project, you need to use the **gradle wrapper** located in the root directory.
Note that right now the project only compiles for NodeJS so there is no common `test` task.

To run all tests in the project, execute:
```shell
./gradlew :check
```

To run all tests inside a module, run: 
```shell
./gradlew :module:check
```

To run the tests only for specific test classes, run:

```shell
./gradlew :module:jsNodeTest --tests org.fim.module.package.class
```
Make sure to match the exact package path of the test class you want to use.
If you want to run all tests for a package instead of only one class you can replace `class` with the wildcard `*`.

## Build

Building the project or modules is similar to executing tests.

To compile the project, execute:
```shell
./gradlew build
```

To compile a specific module, run:
```shell
./gradlew :module:build
```

Building a project/module includes the execution of all tests inside the project/module.

To run the build JS artifact use:
```shell
./gradlew: jsNodeRun
```
Currently, this will start the minimal PoC API and its swagger UI.

## Generate HTML Documentation

This project provides a Gradle task to generate a (HTML) documentation of the source code.
The used plugin is [Dokka](https://kotlinlang.org/docs/dokka-introduction.html).

To generate the documentation, run:
```shell
DOKKA=true ./gradlew dokkaGenerate
```

For more information why the env variable `DOKKA` is set here please refer to the following section 

### Dokka and Multiplatform

At the time of writing Dokka had an issue that would result in errors if one tries to generate HTML documentation for
a Multiplatform-Project that has only one target platform.

To avoid this, you will find an additional unused jvm target in the modules `build.gradle.kts` files that is only "build"
if the env variable `DOKKA` is set.
This allows generating the HTML without impact on the current build settings.
```gradle
kotlin {
  ...
  js(IR) { ... }
  if (System.getenv("DOKKA") == "true") jvm()
  ...
}
```

### Add a module to the documentation

To generate the documentation for all modules add a dokka dependency for each module in the `build.gradle.kts`
file **of the root project**:

```gradle
dependencies {
  dokka(project(":module"))
  /* ... */
}
```

### Add external libraries to the documentation

If the module uses external dependencies, the documentation of those dependencies must be linked inside
the `build.gradle.kts` file **of the module**.

To do so add a `dokka` block analogous to this one to the file:
```gradle
dokka {
    externalDocumentationLinks {
      
      register("datetime") {
        url.set(URI("https://kotlinlang.org/api/kotlinx-datetime/kotlinx-datetime/kotlinx.datetime/"))
        packageListUrl.set(URI("https://kotlinlang.org/api/kotlinx-datetime/kotlinx-datetime/package-list"))
      }
      
      // register external lib what doesn't provide a package list
      register("serialization") { url.set(URI("https://kotlinlang.org/api/kotlinx.serialization/")) }
      
    }
  }
}
```

### Generate the Documentation in the pipeline

While it works just fine to generate the documentation on your local machine like explained above, generating the 
documentation in the pipeline resulted in unresolved dependency errors.
To avoid this, the repositories for plugin and dependency resolution (as defined in `settings.gradle.kts`) are defined in
the root's `build.gradle.kts` as well.

```gradle
repositories {
  mavenCentral()
  gradlePluginPortal()
}
```

## Custom Code Coverage Task

Currently, the code coverage report for this project is not straightforward.
This is because the used Kotlin Multiplatform Plugin doesn't offer direct support for code coverage on JS targets.
To execute unit test on JS, only [Karma](https://karma-runner.github.io/6.4/index.html) for *browser targets*
and [Mocha](https://mochajs.org/) for NodeJS targets are supported.
Since we build for NodeJS the only option for this project is Mocha.  
Code coverage data in Mocha could be collected with [istanbul](https://istanbul.js.org/) but this tool is not supported
by the plugin and thus can't be configured in the Gradle files.

To solve this, a custom Gradle task that runs nyc (the istanbul command) in combination with the js unit tests is defined
in `build.gradle.kts`.   
Below the task for `wallet` is displayed.
Tasks for other modules must be defined analogously.

```gradle
task<NpxTask>("wallet-nyc") {
  dependsOn(tasks.npmInstall)
  command = "nyc"
  args = if (System.getenv("CI") == "true") listOf(
    "--",
    "./gradlew",
    "-g .gradle_home",
    "--build-cache",
    "cleanTest",
    ":wallet:jsNodeTest"
  )
  else listOf("--", "./gradlew", "cleanTest", ":wallet:jsNodeTest")
}
```

The task executes the `nyc` command.
The actual tests executed by Gradle are defined as `args` for the command.
In case the task ws triggered in the pipeline (if the env variable `CI` is set) additional arguments to use the caches
are defined.  
The task runs `cleanTest` in order to ensure all tests are executed. 
This is to avoid faulty measurements due to test cases what Gradle does not execute because
the source code hasn't changed since the last time the tests were executed.

To be able to run `nyc` additional requirements must be met:  
First, the following npm dependencies must be defined for the root project. 
```json
{
  "devDependencies": {
    "istanbul-reports": "^3.1.7",
    "mocha": "^10.8.2",
    "nyc": "^17.1.0",
    "source-map-support": "^0.5.21"
  }
}
```

Second, the pipeline (or your local machine) must provide a nodeJS instance.
For this the nodeJS version to use is defined in `build.gradle.kts` but will only be downloaded in pipeline environments:
```gradle
node {
  version = "22.4.0"
  npmVersion = "10.8.1"
  download = System.getenv("CI") == "true"
}
```

Third, nyc must be configured only to include files that contain the generated JS code of this project and map the 
coverage data to the kotlin source code.
This is done in the `.nycrc` config file in the root project.  
It only includes files that match the pattern `build/js/packages/deer-prototype-*-test/kotlin/deer-prototype-*.js`.
These files are the JS modules created from the Kotlin/JS compiler that execute the test cases of this project.

But since the code of imported node-modules is included in those modules, the resulting coverage reports are misleading 
since they include all of these (uncovered) node-module files.
Because of that the `custom_coverage_report.py` script is used in the pipeline to filter the resulting JSON report for
files that are actually located in the src directory of this project and recalculates the coverage degree.

**NOTE:**  
Since it's not possible to map every generated line of JS code to the Kotlin source code, the coverage report contains 
only a small number of statements that don't match the line count of the project. 
**Thus, the coverage report displayed in the changes view of GitLab Merge-Requests is only meant to be used as an 
 orientation, not as the truth about which lines were executed and which not.**
However, the relative number of executed JS statements and covered code lines should be the same.
