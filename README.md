# Template for Gradle Plugins

[![CI/CD](https://github.com/DanySK/Template-for-Gradle-Plugins/actions/workflows/dispatcher.yml/badge.svg)](https://github.com/DanySK/Template-for-Gradle-Plugins/actions/workflows/dispatcher.yml)

A template repository for writing, testing, and releasing Gradle plugins in Kotlin.

It contains a minimal working plugin and everything needed to publish it:

- **Testing**: functional tests described in YAML and executed with Gradle TestKit, on multiple JVM versions
- **Code quality**: ktlint, detekt, and copy-paste detection, with compiler warnings treated as errors
- **Releases**: automatic versioning and publication on the Gradle Plugin Portal, Maven Central, and GitHub Packages
- **Automation**: GitHub Actions workflows, Git hooks, and dependency updates via Renovate and Mergify

## Getting started

1. Select **Use this template** on GitHub, then clone the new repository.
2. Build the project and run all checks:

   ```bash
   ./gradlew build
   ```

3. Work through the [customization checklist](#customization-checklist).

The build installs Git hooks that run `ktlintCheck` before each commit
and require [conventional commit](https://www.conventionalcommits.org/) messages.

## Customization checklist

### Project

- [ ] `settings.gradle.kts`: change `rootProject.name`
- [ ] `build.gradle.kts`: change
  - `group` and `description`
  - the contents of `ProjectInfo`: name, website, implementation class, and tags
  - the GitHub Packages URL and user, and the developer information, in `publishOnCentral`
- [ ] `src/main/kotlin`: rename the package and replace `HelloGradle.kt` with your plugin
- [ ] `src/test`: rename the package in **both** `kotlin` and `resources`: they must match, or the tests are not found
- [ ] `src/test/resources/**/build.gradle.kts`: apply the new plugin id, which is `<group>.<rootProject.name>`
- [ ] `LICENSE`: change the copyright holder, or pick another license
- [ ] `renovate.json` and `.mergify.yml`: replace the shared configurations with your own
- [ ] `README.md`: describe your plugin

### Continuous integration secrets

Configure these in the repository settings, under **Secrets and variables → Actions**:

| Secret | Purpose |
|---|---|
| `DEPLOYMENT_TOKEN` | GitHub token used to check out the repository and push release commits and tags |
| `GRADLE_PUBLISH_KEY` | Gradle Plugin Portal API key |
| `GRADLE_PUBLISH_SECRET` | Gradle Plugin Portal API secret |
| `MAVEN_CENTRAL_USERNAME` | Maven Central Portal token username |
| `MAVEN_CENTRAL_PASSWORD` | Maven Central Portal token password |
| `SIGNING_KEY` | ASCII-armored PGP private key used to sign the artifacts |
| `SIGNING_PASSWORD` | Passphrase of the PGP key |
| `CODECOV_TOKEN` | Codecov upload token |

## The example plugin

The template plugin adds a `hello` extension and a `hello` task:

```kotlin
plugins {
    id("org.danilopianini.template-for-gradle-plugins") version "<version>"
}

hello {
    author.set("Danilo Pianini")
}
```

```console
$ ./gradlew -q hello
Hello from Danilo Pianini
```

## Writing tests

Each test is a small Gradle project with a `test.yaml` file, stored in its own folder under
`src/test/resources/org/danilopianini/gradle/test/`.
Every project is copied into a temporary folder and built with the plugin on its classpath.
To add a test, add a folder: no Kotlin code is required.

```yaml
tests:
  - description: "A greeting should get printed"
    configuration:
      tasks: hello
      options: --stacktrace
    expectation:
      output_contains: "Hello from Danilo Pianini"
      success: hello
```

`configuration` supports:

| Key | Meaning |
|---|---|
| `tasks` | Tasks to run (required) |
| `options` | Additional Gradle command line options |

`expectation` supports:

| Key | Meaning |
|---|---|
| `success` | Tasks that must succeed |
| `failure` | Tasks that must fail; if present, the whole build is expected to fail |
| `output_contains` | Text that must appear in the output |
| `output_doesnt_contain` | Text that must not appear in the output |
| `file_exists` | Files that must exist after the build |

Each `file_exists` entry has a `name`, relative to the test project, and can also check:

- `content`: the exact content of the file
- `findRegex`: regular expressions, each of which must match at least one entire line
- `permissions`: any of `R`, `W`, and `X`

## Useful commands

| Command | Effect |
|---|---|
| `./gradlew build` | Compile, test, and run all checks |
| `./gradlew test` | Run the tests on the default JVM only |
| `./gradlew ktlintFormat` | Fix formatting issues |
| `./gradlew dokkaGenerate` | Generate the API documentation |

Dependency and plugin versions are in `gradle/libs.versions.toml`;
those of the settings plugins are in `settings.gradle.kts`.

## Continuous integration and releases

The CI builds the project on Linux and Windows, and also on macOS for the `master` branch.

If the build succeeds, [semantic-release](https://semantic-release.gitbook.io/) computes the next version
from the commit messages and publishes it. There is no version number to update by hand.

| Commit type | Release |
|---|---|
| any type followed by `!`, such as `feat!` | major |
| `feat`, `chore(api-deps)` | minor |
| `fix`, `docs`, `perf`, `revert`, `chore(core-deps)` | patch |
| anything else, such as `build`, `ci`, `test`, `style`, `refactor`, and other `chore`s | none |

The publication commands are in `release.config.mjs`.

## License

Released under the [MIT License](LICENSE).
