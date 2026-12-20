# Gradle Library Template

Kotlin/JVM library starter for GitHub Packages and JitPack.

## Publishing

The project applies `maven-publish`.

For GitHub Packages, CI uses the built-in `GITHUB_ACTOR` and `GITHUB_TOKEN` credentials. Local publishing can use Gradle properties `gpr.user`, `gpr.key`, and `GITHUB_REPOSITORY`.

JitPack builds the Maven publication from tagged revisions and requires no repository secret.

Change `GROUP`, `VERSION_NAME`, and `POM_ARTIFACT_ID` in `gradle.properties`.

## Workflows

`.github/workflow-request.yml` records desired automation, not active bindings. Submit new non-CI implementations for [central review and onboarding](https://github.com/HereLiesAz/workflows/blob/main/docs/REPOSITORY_ONBOARDING.md). Ordinary CI runs in this repository; when adding CI, use the optional `HereLiesAz/workflows/.github/actions/ci-report@main` report step with `id-token: write`. The Worker routes admitted central workflows directly; reviewed CodeQL alone may overflow to the secondary executor. Releases and credentials stay primary. Do not add dispatch proxies or copy central secrets.

Read [workflow outcomes](.github/workflows/README.md) and [live progress](https://github.com/HereLiesAz/workflows/blob/main/docs/WORKFLOW_OUTCOMES.md#live-progress-subscriptions); use badge JSON for the exact execution and attempt, not the hand-off tracker. After cloning, verify the badge URL uses the new repository ID. Central archives follow the origin; local CI logs remain in native Actions.
