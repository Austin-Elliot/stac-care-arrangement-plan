# About this fork

This is a STAc training fork of the Ministry of Justice's open-source [Care Arrangement Plan](https://github.com/ministryofjustice/care-arrangement-plan) service (MIT licence). It is not the live service, it is not run by the Ministry of Justice, and nothing in it should be used by real parents. The simulation's environments are private and contain no real user data.

What is different from the upstream repository:

- **Hosting.** Upstream deploys to MoJ Cloud Platform (Kubernetes). This fork deploys to a STAc AWS account: one App Runner service per environment, run by the STAc platform team. `deploy/` is upstream's Cloud Platform configuration, kept for reference and not used.
- **Pipeline.** `.github/workflows/pipeline.yml` builds the image once on `main`, deploys it to development and staging, and waits for approval before production. `deploy.yml` and `build-push-image.yml` are rewritten for that; `release.yml`, `release-trigger.yml` and `snyk-security.yml` are removed because they target upstream's infrastructure and accounts.
- **Version in the image.** The Dockerfile bakes the commit, branch and build number into the image, so `/health` reports what is actually running in each environment.
- **Team files.** Pull request and issue templates, CODEOWNERS, CodeQL, and `docs/team/` with how this team works.

Everything else is upstream's code, tests and documentation, and upstream's README is still the best guide to running it locally.
