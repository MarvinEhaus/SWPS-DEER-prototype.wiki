# CI/CD Pipeline

This project uses a CI/CD pipeline. The pipeline is triggered when:
- A commit is pushed to a remote branch assigned to an MR
- Changes are merged or pushed to the `dev` or `master` branches

Which jobs are triggered depends on what changes have been made and whether the pipeline is running on an MR or
on `dev` or `master`.

Further reading:
- [https://docs.gitlab.com/ci/pipelines/](https://docs.gitlab.com/ci/pipelines/)
- [https://docs.gitlab.com/ci/jobs/](https://docs.gitlab.com/ci/jobs/)
- [https://docs.gitlab.com/ci/variables/predefined_variables/](https://docs.gitlab.com/ci/variables/predefined_variables/)

## Pipeline Configuration

### Docker Image

The pipeline uses a preconfigured Docker image (`$CI_REGISTRY_IMAGE:job-image`) that contains all necessary dependencies.
The image is built in the `build-docker` job and includes:
- Gradle
- Node.js 22.4.0 (via nvm)
- npm
- Python with anybadge
- Additional build tools

### Modular Structure

The pipeline uses a template-based approach with the following main components:

1. **Main Pipeline** (`.gitlab-ci.yml`):
  - Controls the overall build process
  - Generates module-specific pipelines
  - Collects and aggregates reports
  - A manual publish-job is created if changes are pushed to `master`

2. **Module Template** (`.module-template.yml`):
  - Defines standardized jobs per module
  - Instantiated via `ytt` for each module

### Stages

The pipeline is divided into the following stages:
- `triggers`: Initiates module-specific pipelines
- `test`: Executes tests and coverage analysis
- `deploy`: Collects reports and generates documentation or publishes the wallet module

### Jobs per Module

The jobs defined for each module are:
- a build job that executes the Gradle ":assemble" task
- a test job that executes the unit tests for a module
- a coverage job that collects test coverage data
- a trigger job for each wallet's child pipeline in the main pipeline

These jobs extend a "base module job," that defines the execution rules for these jobs.
This helps to reduce network traffic since it disables the default download of artifacts from previous jobs and removes
default dependencies on previous jobs.

```yaml
.base-job:
  dependencies: [ ]
  needs: [ ]
  artifacts:
    expire_in: 2 weeks
```

Please refer to the GitLab documentation for more information on job dependencies, extending jobs, or job rules:
- [Hidden Jobs](https://docs.gitlab.com/ci/jobs/#hide-a-job)
- [Use `extends` to reuse configuration sections ](https://docs.gitlab.com/ci/yaml/yaml_optimization/#use-extends-to-reuse-configuration-sections)
- [Job rules](https://docs.gitlab.com/ci/jobs/job_rules/)

#### Coverage

Collecting code coverage in this project is currently not straightforward, as at the time of writing Kotlin
Multiplatform Projects doesn't support code coverage for JS.
For this reason, a custom Gradle task has been defined to run in the coverage job.

For more information about this refer to [Gradle: Custom Code Coverage Task](Gradle#Custom-Code-Coverage-Task)

Due to the limitations of this custom Gradle task, an additional step is required to filter node modules from the
coverage report.
To do this, the job also executes the `custom_coverage_report.py` script located in the project's root directory.
This script extracts the module file entries from the generated JSON report and prints the coverage to the log,
which is then used to generate the coverage report for gitlab as described here
[Code Coverage](https://docs.gitlab.com/ci/testing/code_coverage/).

[The `coverage` keyword](https://docs.gitlab.com/ci/yaml/#coverage)

### Code Quality
The main pipeline integrates automatic code quality analysis:
1. **Code Quality Scan**:
  - Uses GitLab's built-in CodeClimate tool
  - Generates JSON and HTML reports
  - Runs on MRs and dev/master branches

2. **Quality Badge**:
  - Generates a quality badge for the repository
  - Only updated on dev/master

The built-in (but lately deprecated) CodeClimate tool is used for code quality scanning.
[https://docs.gitlab.com/ci/testing/code_quality_codeclimate_scanning/](https://docs.gitlab.com/ci/testing/code_quality_codeclimate_scanning/)

**Note:** two jobs are needed for this as stated in the documentation above, one to generate the JSON report for the
report widget in the MR, one for the HTML report.

Since **the MR widget only shows findings affected by the changes**, the HTML artifact can be used to see all findings.

If the code quality job was run on `master` or `dev`, then the `code_quality_badge` job is run to create the code quality
badge that can be seen on the repository main page.
This job runs once for all modules, and is the only job that uses a different docker image to run the `anybadge` python
package.
To create the badge, the job runs the `create_code_quality_badge.py` badge, which is also located in the project's root
directory.

Please refer to the GitLab documentation for more information:
- [Builtin Code Quality CI/CD Template](https://docs.gitlab.com/ci/testing/code_quality/#use-the-built-in-code-quality-cicd-template-deprecated)
- [Runner Configuration for CodeClimate](https://docs.gitlab.com/ci/testing/code_quality_codeclimate_scanning/#change-runner-configuration)

### Documentation
Code documentation is automatically generated via Dokka in the main pipeline:
- Runs only on dev/master
- Executes only when changes are made to src files
- Available through GitLab Pages

The `pages` job is only executed on `dev` or `master` and only if src files have changed.
The job runs `:dokkaGenerate`. Note that it also defines an ENV variable `DOKKA` due to a dokka limitation on
Kotlin multiplatform projects that is explained in [Gradle: Generate HTML Documentation](Gradle#Generate-HTML-Documentation)

The generated HTML is then published using [GitLab Pages](https://docs.gitlab.com/user/project/pages/introduction/)
and can be found at [https://deer.pages.fraunhofer.de/deer-prototype/](https://deer.pages.fraunhofer.de/deer-prototype/)

### Caching
The pipeline utilizes two caching levels:
1. **Branch-specific cache**:
``` yaml
   key: cache-$CI_COMMIT_REF_SLUG
   paths:
     - .gradle/
     - build/
```
2. **Gradle Wrapper Cache**:
``` yaml
   key:
     files: [gradle/wrapper/gradle-wrapper.properties]
   paths:
     - .gradle_home/
```

This reduces the pipeline runtime significantly because it allows reusing the wrapper instead of downloading it each
time, and it allows using the Gradle intern build- and configuration-cache, so that tasks are not repeated unless
necessary.

For more information about caching, please refer to [https://docs.gitlab.com/ci/caching/](https://docs.gitlab.com/ci/caching/)

### Report Aggregation
The main pipeline automatically collects test reports and coverage reports from the child pipelines.
These are aggregated through the job and displayed in GitLab. (see `collect-reports`)

### Publishing

If changes are pushed to `master`, then a manual `publish` job is created to publish the wallet module as a maven 
package to the GitLab package registry.

This job executes the `./gradlew publish` task and can be run manually at the end of the pipeline.

## Technical Details
### Runner Configuration
- Uses Docker executor
- Defined build directories under `/builds`
- Cache directory under `/cache`

The pipeline jobs of this project are executed by one Gitlab Runner hosted in a VM in the FhG Network.
It could be reached **only from the FhG Intranet or VPN (?)** via ssh on:
```shell
ssh deer@deer-wi.fit.fraunhofer.de
```
The password was distributed from MIT to the team. So if you need access, reach out to your team lead.

For documentation on how to (re-)start the runner, please see
```shell
sudo gitlab-runner --help
```

The configuration file is located at `/etc/gitlab-runner/config.toml`

### Configuration

For detailed documentation on configuring and managing the runner, please see the GitLab documentation pages.
- [https://docs.gitlab.com/runner/](https://docs.gitlab.com/runner/)
- [https://docs.gitlab.com/runner/configuration/advanced-configuration/](https://docs.gitlab.com/runner/configuration/advanced-configuration/)
- [https://docs.gitlab.com/ci/testing/code_quality_codeclimate_scanning/#change-runner-configuration](https://docs.gitlab.com/ci/testing/code_quality_codeclimate_scanning/#change-runner-configuration)

The runner is configured to execute the jobs in a **docker container** and allows **custom build directories**
(as already noted above).
The docker container has to mount the volume used for the build directories.
In the current setup `/builds` is used for this.
Otherwise, they would be removed after each job.
The same holds for the `/cache` directory.

Because every job per branch has his own build directory, the runner is required to clean up frequently so it doesn't
run out of memory.
This is done by a _cronjob_ that removes all build directories located at ``/builds`` every sunday at midnight.

**Note**: That the `clear runner cache` button in GitLab **does not delete any files**!

**Note**: since gitlab-runner is registered and executed with sudo rights, the cronjob removing files created from the
runner had to be registered with sudo rights too.
Use this command to manage the cronjobs on the VM:
```shell
sudo crontab -e
```

For more information about cronjobs please see [https://wiki.ubuntuusers.de/Cron/](https://wiki.ubuntuusers.de/Cron/)


**Note**: the gitlab-runner is registered and executed with sudo rights.
