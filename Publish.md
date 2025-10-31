# Publish

The wallet module is published as a maven package to the GitLab package registry of the project.
**To see how to import the package, please refer to the [Import](Import) section.**

## Gradle setup for publishing

To publish a module, its `build.gradle` file must contain the following publish-section:
```kotlin
publishing {
    repositories {
        maven {
            url = uri("https://gitlab.cc-asp.fraunhofer.de/api/v4/projects/64448/packages/maven")
            credentials(HttpHeaderCredentials::class) {
                name =  if (System.getenv("CI") == "true") "Job-Token" else "Private-Token"
                value = if (System.getenv("CI") == "true") System.getenv("CI_JOB_TOKEN")
                else findProperty("gitLabPrivateToken") as String? // the variable resides in $GRADLE_USER_HOME/gradle.properties
            }
            authentication {
                create("header", HttpHeaderAuthentication::class)
            }
        }
    }
}
```

This defines the maven repository of the project and uses Job-Token authentication in the CI/CD pipeline.
Other repositories, like `mavenLocal()`, or even `mavenCentral()` can be used as well.

### Setup for local publishing

As long as the publish-task is executed by a pipeline job, the `CI_JOB_TOKEN` environment variable is used for 
authentication.
To publish the module from your own machine, the `gitLabPrivateToken` property must be set in the 
`$GRADLE_USER_HOME/gradle.properties` file.
This is **not** the gradle-directory in this project!
**Do not add any authentication credentials to files in this git repository!**

The `$GRADLE_USER_HOME/` directory is the location Gradle (**not the wrapper**) is installed to on your machine.
On Linux, this is usually `~/.gradle/`.

On how to generate a private GitLab-Token, please refer to the [GitLab documentation](https://docs.gitlab.com/user/profile/personal_access_tokens/).

Eventually your `~/.gradle/gradle.properties` file should look like this:
```yaml
gitLabPrivateToken=<your-token>
```

With your token set, you may now publish the module from your local machine by running the `./gradlew publish` command.

### Expose module dependencies for the user

In the case of the wallet module, there are currently two dependencies that need to be exposed to the user.
As the user should not have to add any dependencies to their project, the dependencies are added to the `api` configuration.
This is done by adding dependencies using the `api()` function rather than the `implementation()` function.

For example, the relevant part of the `build.gradle.kts` file of the wallet module looks like this:
```kotlin
/* ... */
sourceSets {
    /* ... */
    commonMain.dependencies {
        api("org.jetbrains.kotlinx:kotlinx-serialization-json:1.7.1")
        implementation("org.jetbrains.kotlinx:kotlinx-datetime:0.6.0")
        implementation(project.dependencies.platform("org.kotlincrypto.hash:bom:0.5.1"))
        implementation("org.kotlincrypto.hash:md")
        api("com.ionspin.kotlin:bignum:0.3.10")
        implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.9.0")
        implementation("io.github.oshai:kotlin-logging:7.0.0")
    }
    /* ... */
}
/* ... */
```
This exposes the `kotlinx-serialization-json` and `bignum` dependencies to the user, so that they do not have to add 
them to their project but can use the wallet module as is.

### Exclude the circomlib submodule from publish

The wallet module contains a submodule called `circomlib`.
**This submodule must not be published to the package registry!**
As it would corrupt the package naming and versioning.
To exclude the submodule from publishing, the `build.gradle.kts` file of the wallet module must be configured with a 
custom task as follows:
```kotlin
tasks.named("jsProcessResources", ProcessResources::class) {
    exclude("**/circomlib/**")
    exclude("**/snarkjs_ceremony/circomlib/**")
}
```
This excludes the `circomlib` directory from the JS resources.
If the user wants to use the circomlib submodule to compile their own circuits, they must add it to their project manually.

### Publish the package with JS resources

Publishing a multiplatform package with JS resources requires further configuration.
This is because resources are not copied to the JS output directory by default.

To publish the package with JS resources, the `build.gradle.kts` file must be configured as follows:
```kotlin
plugins {
    kotlin("multiplatform")
    id("maven-publish")
    id("dev.opensavvy.resources.producer") version "0.5.1"
    /*...*/
}
```
This adds the `dev.opensavvy.resources.producer` plugin is used to generate the JS resources.
The plugin requires the kotlin-multiplatform plugin to be applied. 
For more information, please refer to the [plugin documentation](https://gitlab.com/opensavvy/automation/kotlin-js-resources).

The plugin adds the `jsProcessResources` task to the `publish` task.
This creates an extra zip file containing the JS resources in the maven package.

To access these resources in the user's project, another plugin must be applied and configured.
Please refer to the [Import section](Import) for more information.

## Run the publish-job

The CI/CD pipeline creates a manual publish-job every time changes are pushed to the `master` branch.
To run the publish-job, wait until the pipeline is finished and run the job by clicking on the play button in the 
pipeline overview on GitLab.
