# Sidecar images on moving env tags

Last updated: 21/12/26

Status: proposed. Tracked in [platform-infrastructure#765](https://github.com/wellcomecollection/platform-infrastructure/issues/765).

---

## Context

The platform builds these sidecar images in platform-infrastructure and tags each with its build commit:

- `fluentbit`, which ships container logs
- `nginx_apigw`, a proxy between API Gateway and app containers
- `nginx_frontend`, a proxy in front of web apps
- `nginx_frontend_identity`, a proxy in front of the identity web app

The three nginx images are targets of one Dockerfile. `sidecars/terraform` writes the current tag to an SSM parameter per environment in every account, and consuming Terraform roots read it at plan time. A new sidecar version therefore reaches a service only through a plan and apply in each consuming root, first for stage and then for prod. The fluentbit 3.5.13 roll in December 2026 took 28 applies for a one-line image change, and the nginx 1.30.9 roll had the same shape.

Images are only rebuilt when someone changes a Dockerfile, so fixes to base image packages arrive when Inspector reports them and someone starts a roll. App images already avoid the per-root apply by deploying a moving `env.stage` or `env.prod` tag and forcing a new deployment.

ECS resolves a tag to an image digest when a service deployment starts and uses that digest for every task in the deployment, including scale-up, so a moved tag reaches a service only on its next deployment. Tasks started directly with `RunTask`, as the catalogue pipeline's step functions do, resolve the tag again at each launch: five graph-extractor tasks started from one task definition revision between 7 and 10 December 2026 each ran a different digest of `env.2026-09-30`.

The sidecar image is named in each consumer's task definition, which Terraform manages, so a consumer cannot carry the image its stage tested on to prod without a Terraform change. A single tag would send every image that passes the build checks to the next prod deploy and to the next pipeline task. Two tags let stage run an image before prod can take it, and give one place to hold back or roll back a sidecar.

## Decision

1. **The platform-infrastructure repo rebuilds the sidecar images nightly and smoke tests them.** A scheduled GitHub Actions workflow rebuilds each image from its base without cache and starts the container in a smoke test before tagging anything. Only an image that passes gets a commit tag and moves `env.stage`. The build skips the push when nothing installed in the image has changed since the image `env.stage` points at.
2. **Sidecar repositories allow the env tags to move.** They use `IMMUTABLE_WITH_EXCLUSION` with an `env.*` filter, so commit tags stay immutable. App repositories keep `IMMUTABLE`. This reverses the reasoning recorded in `images/terraform/repo_pair/main.tf` for these repositories only; a moved env tag leaves the commit tag on the old image.
3. **Consumers reference the env tags.** Each consuming root passes `env.stage` or `env.prod` as the sidecar `container_tag` in place of the SSM value. The workflows keep writing the current commit to the SSM parameters as a record of what each tag points at.
4. **Consumers own redeployment and testing.** Each consuming repository redeploys its stage services nightly, and may rebuild its own app images in the same job. Consumers are expected to redeploy every prod service at least weekly, on their own schedule. The platform does not deploy other teams' services.
5. **Promotion to prod is approved by hand.** A `workflow_dispatch` workflow moves `env.prod` to the image `env.stage` points at, behind a GitHub environment whose reviewers are the platform team.

## Consequences

- A sidecar fix reaches every service on its next deployment, with no Terraform change. Consuming roots need one last apply to move to the env tags, done as each root is next touched.
- A fix reaches a service only when that service redeploys, while the vulnerability remediation clock keeps running.
- The catalogue pipeline and adapters have no stage. Their step-function tasks will take a new `env.prod` on their next run, without a redeploy, so they get fixes and faults sooner than services do.
- Task definitions no longer record the running sidecar version. ECS deployments and Inspector show it by digest, and the SSM parameters show what each tag points at.
- Any app deploy or apply also picks up whatever the env tag points at. A sidecar configuration change in a task definition still needs Terraform.
- Services maintained by a supplier would need the supplier to adopt the env tags and own their redeploys.
