# Moderne Inc. GitHub Automation

Public reusable GitHub Actions workflows.

| Workflow | Purpose |
|----|----|
| [ci-gradle](.github/workflows/ci-gradle.yml) | Standardized way to checkout and build / test a Gradle application |
| [publish-containerized-snapshot](.github/workflows/publish-containerized-snapshot.yml) | Build and publish a snapshot Docker image of a Gradle application to ECR |
| [repository-backup](.github/workflows/repository-backup.yml) | Back up the repository's branches and tags as a Git bundle in an AWS S3 bucket |

Public OpenRewrite repositories use the equivalents in
[openrewrite/gh-automation](https://github.com/openrewrite/gh-automation) instead.
