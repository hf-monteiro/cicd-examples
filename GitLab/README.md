# GitLab CI Configuration Examples

This folder contains a collection of `gitlab-ci.yml` examples for various use cases and project environments. These examples are designed to help you get started with GitLab CI/CD pipelines, showcasing different strategies for building, testing, and deploying your applications.

## Getting Started

To use these examples, you'll need a GitLab account and a project where you can set up CI/CD pipelines. If you're new to GitLab CI/CD, it's recommended to read through [GitLab's CI/CD documentation](https://docs.gitlab.com/ee/ci/) to get familiar with the basics.

## Examples Overview

Below is a brief overview of each example included in this repository. For more detailed information, please refer to the specific configuration files and their comments.

- **tf complete pipeline**: automates Terraform workflows across development, staging, QA, and production environments, one branch and GitLab-managed state per environment.
  - [GitLab/tf-complete-gitlab-ci.yml](tf-complete-gitlab-ci.yml)
- **multi-env pipeline**: builds and scans a Java service, deploys it to ECS dev, and promotes it to QA, stage and prod with version tags.
  - [GitLab/multi-env-gitlab-ci.yml](multi-env-gitlab-ci.yml)
- **multi-build pipeline**: repeats build, publish and deploy jobs per environment, selected by the tag suffix.
  - [GitLab/multi-build-gitlab-ci.yml](multi-build-gitlab-ci.yml)
- **tf single env pipeline**: automates Terraform workflows for a single (dev) environment.
  - [GitLab/tf-single-env-gitlab-ci.yml](tf-single-env-gitlab-ci.yml)


## How to Use

To use an example in your project:

1. Copy the gitlab-ci file that you want to use from the example directory to the root of your GitLab project. And then rename it to `.gitlab-ci.yml` 
2. Customize the file as needed for your project's specific requirements.
3. Commit and push the `.gitlab-ci.yml` file to your GitLab repository.
4. GitLab will automatically detect the file and start running your CI/CD pipeline based on the configurations provided.
