
To import the published wallet package into your project, you have to configure projects `gradle.build` file with 
more than just the dependency.

Further, you have to make sure to meet the prerequisites listed in [Getting Started](Home).

## Add required plugins

The wallet package relies on the kotlin serialization plugin.
Below you will see that in addition, a plugin for JS resources is required as well.

Make sure to name your src-directory `src/commonMain`, `src/jsMain`, etc., as the `dev.opensavvy.resources.consumer` 
plugin is not compatible with other directory names.

So your `build.gradle.kts` file must at least include the following plugins:
```kotlin
plugins {
    kotlin("multiplatform") version "2.0.20"
    kotlin("plugin.serialization") version "2.0.20"
    id("dev.opensavvy.resources.consumer") version "0.5.1"
}
```

## Configure the maven repository

To include the package as gradle-dependency, you have to add the maven repository in your `settings.gradle.kts` or 
`build.gradle.kts` file:
```kotlin
repositories {
    mavenCentral()
    gradlePluginPortal()
    maven {
        url = uri("https://gitlab.cc-asp.fraunhofer.de/api/v4/projects/64448/packages/maven")
        credentials(HttpHeaderCredentials::class) {
            name = "Private-Token"
            value = findProperty("gitLabPrivateToken") as String? 
            // the variable resides in $GRADLE_USER_HOME/gradle.properties
        }
        authentication {
            create("header", HttpHeaderAuthentication::class)
        }
    }
}
```

To include the maven package registry of this project in to your own project the `gitLabPrivateToken` property must be 
set in the `$GRADLE_USER_HOME/gradle.properties` file.
This is **not** the gradle-directory of the Gradle wrapper in your project!
**Do not add any authentication credentials to files in a git repository!**

The `$GRADLE_USER_HOME/` directory is the location Gradle (**not the wrapper**) is installed to on your machine.
On Linux, this is usually `~/.gradle/`.

On how to generate a private GitLab-Token, please refer to the [GitLab documentation](https://docs.gitlab.com/user/profile/personal_access_tokens/).

Eventually your `~/.gradle/gradle.properties` file should look like this:
```yaml
gitLabPrivateToken=<your-token>
```

## Add the dependencies and include required JS resources in your build

As mentioned above, the wallet package relies on the `dev.opensavvy.resources.consumer` plugin.
This is because the JS resources are not included in your projects built by default but are required for the wallet 
package to work.

So eventually your can include the wallet package in your `build.gradle.kts` file should like this:
```kotlin
kotlin {
    
    js(IR) { /*...*/ }

    // Configure the JS resources consumer plugin
    kotlinJsResConsumer {
        directory.set("")
    }

    sourceSets {
        commonMain.dependencies {
            implementation("org.fim.wallet:wallet:0.1.0")
        }
        jsMain.dependencies {
            // Include the JS dependencies of the wallet package explicitly
            implementation("org.fim.wallet:wallet-js:0.1.0")
        }
        dependencies {
            // Configure the JS dependencies of the wallet package as the source for the JS resources consumer plugin
            jsConsumedResources("org.fim.wallet:wallet-js:0.1.0")
        }
    }
}
```
