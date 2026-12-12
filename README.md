# GitLab CI/CD Pipeline Examples

[![CI](https://github.com/hf-monteiro/cicd-examples/actions/workflows/ci.yml/badge.svg)](https://github.com/hf-monteiro/cicd-examples/actions/workflows/ci.yml)

GitLab CI/CD pipeline examples: two for Java services that build, scan and deploy containers to Amazon ECS, and two for Terraform using GitLab-managed state.

## Architecture

```mermaid
flowchart LR
    subgraph "Multi-Environment Pipeline (multi-env-gitlab-ci.yml)"
        B["build\nMaven build + tests"]
        T["test\nSonarCloud · SAST\nDependency + secret scans"]
        MR["mr-deploy\nDeploy MR to dev"]
        REG["regression\nEnd-to-end + REST Assured"]
        TAG["tag\nTag dev builds on main"]
        VER["version\nVersion from tag"]
        PUB["publish\nPush image to ECR"]
        DEP["deploy\nECS dev"]
        PRO["promote\nRetag image → ECS qa / stage / prod\n(tag x.y.z-qa / -stage / -prod)"]

        B --> T --> MR --> REG --> TAG --> VER --> PUB --> DEP --> PRO
    end
```

```mermaid
flowchart LR
    subgraph "Terraform Pipelines (tf-*.yml)"
        TF_V["validate\ngitlab-terraform validate"]
        TF_P["plan\nper environment"]
        TF_A["apply\nmanual"]

        TF_V --> TF_P --> TF_A
    end
```

## Available Pipelines

| File | Description |
|------|-------------|
| `multi-env-gitlab-ci.yml` | Java service pipeline: Maven build, SonarCloud (from a shared pipeline library), GitLab SAST, dependency and secret scanning, MR deploys to dev, regression tests, version tagging, ECR publish and ECS deploy. Promotion to QA, stage and prod runs when a tag like `1.2.3-qa` is pushed, and stage/prod tags also trigger a downstream `exp/tools/release-utilities` pipeline that updates Jira. |
| `multi-build-gitlab-ci.yml` | Build, publish and deploy jobs repeated per environment, each triggered by a tag ending in `-dev`, `-qa`, `-stage` or `-prod`; integration tests use Testcontainers on Docker-in-Docker. |
| `tf-single-env-gitlab-ci.yml` | Terraform for one (dev) environment: validate and plan on merge requests, plan on `main`, and a manual apply. |
| `tf-complete-gitlab-ci.yml` | Terraform for dev, stage, QA and prod, each mapped to a branch (`master`, `stage`, `qa`, `prod`) with its own GitLab-managed state. Applies are manual and, for merge requests, require approval. |

## Key Features

- **Docker-in-Docker:** container builds and Testcontainers inside CI jobs
- **SonarCloud:** code quality through a shared pipeline library (`include: project:`)
- **Security scanning:** GitLab SAST, dependency scanning and secret detection templates
- **Tag-driven releases:** version tags select which environment a build is published and deployed to
- **GitLab-managed Terraform state:** `gitlab-terraform` with one state per environment
- **Manual applies:** Terraform changes wait for someone to run the apply job
- **No stored AWS keys:** jobs authenticate with GitLab OIDC ID tokens and assume an IAM role per environment

## Usage

1. Copy the relevant `.yml` file to `.gitlab-ci.yml` in your repository.
2. Adjust the variables at the top of the file (images, project keys, ECS cluster and service names).
3. Create an IAM OIDC identity provider for GitLab and one IAM role per environment that trusts your project (audience `sts.amazonaws.com`), then set `AWS_ROLE_ARN_DEV`, `AWS_ROLE_ARN_QA`, `AWS_ROLE_ARN_STAGE` and `AWS_ROLE_ARN_PROD` as CI/CD variables, along with the ECR addresses and the Sonar token. `tf-single-env-gitlab-ci.yml` instead calls `aws sts assume-role-with-web-identity` with a role ARN in the file.
4. In `multi-env-gitlab-ci.yml`, replace the `exp/pipeline-library` includes and the `exp/tools/release-utilities` trigger with your own projects, or remove them.
5. Commit and push to trigger the pipeline.

## License

Released under the [MIT License](LICENSE).
