# Updating Base AMIs in Wellcome Collection AWS Accounts

Last updated: 22/12/26

---

## Context

We use a number of base AMIs in our AWS accounts to provide a consistent starting point for our EC2 instances. These AMIs are based on the latest Amazon Linux 2023 releases and must be updated regularly to ensure security and compatibility with our applications.

There are a number of agents installed on these base AMIs, including the SSM agent, all of which need to be able to report their status and health back to our monitoring systems.

## AWS Image Builder

We will use [AWS Image Builder](https://aws.amazon.com/image-builder/) to automate the creation and maintenance of our base AMIs. This service allows us to define a pipeline that builds, tests, and distributes AMIs based on our specifications. This infrastructure is terraformed in the platform account and described here: https://github.com/wellcomecollection/platform-infrastructure/tree/main/images/terraform/image-builder

There are two pipelines, one for a plain Amazon Linux 2023 image and one for the ECS-optimised image. Each starts from the AMI that AWS currently recommends, applies outstanding security updates and installs our security agents.

Images are distributed from the platform account to the other accounts using Image Builder distribution pipelines. This allows us to maintain a single source of truth for our base AMIs while ensuring that all accounts have access to the latest versions.

## AMI Consumers

The following teams and services consume the base AMIs:

- Archivematica Infrastructure: Base AMIs for container hosts and bastion hosts.
- Goobi Infrastructure: Base AMIs for container hosts and bastion hosts.
- Digirati Infrastructure: Base AMIs for container hosts and bastion hosts.

## Decision

We will use AWS Image Builder to automate the creation and maintenance of our base AMIs. This will allow us to:

- Ensure that all base AMIs are built consistently and reliably.
- Reduce the time and effort required to update and maintain base AMIs.
- Improve the security and compliance posture of our EC2 instances by ensuring that they are always running the latest, patched versions of the underlying operating system and software.
- Provide a clear and auditable process for updating base AMIs.

AMIs are re-built every week, early on Monday morning. The process includes:

- Starting from the latest Amazon Linux 2023 AMI published by AWS.
- Applying security updates and installing the latest versions of the required agents.
- Running tests to ensure that the AMI is functioning correctly.
- Distributing the updated AMI to all relevant accounts using Image Builder distribution pipelines.
- Ensuring that all EC2 instances using the base AMI are updated to the latest version within a reasonable timeframe, typically within 2 weeks of the new AMI being available.

## Retention of old AMIs

A weekly build adds two AMIs to every account that receives them, so old builds have to be removed. Each pipeline has an Image Builder lifecycle policy that does this once a day.

- **Builds are deleted when they are six months old.** An old AMI costs little to keep, and a long window leaves room to roll a host back or to investigate what an instance was launched from.
- **One build past that age is kept for each recipe version.** If a pipeline stops building, there is still an image to launch from.
- **An AMI that launched an instance in the last four weeks is left alone.** Something still launching from an AMI that old is pinned to it. Image Builder stops managing an AMI it has skipped this way, so it has to be deleted by hand once nothing uses it.
- **The AMI and its snapshots are deleted together**, in the platform account and in each account the build was distributed to.
- **Deleted AMIs and snapshots stay in the Recycle Bin for 14 days** in every account, so a deletion can be undone.

### How the policy is set up

The policy selects builds by a tag that the pipeline puts on every image it produces. Selecting by recipe does not work for us, because the recipe version changes whenever a component changes and the policy then stops matching the builds made before it.

In our testing, the number of builds to keep was counted among the builds already past the age, and builds younger than six months did not count towards it. We first set it to 10 as a safety margin. With weekly builds that meant nothing would be deleted until an eleventh build passed six months, and the policy ran daily for twelve days without removing anything. It is now 1.

Image Builder may only delete a snapshot that carries its `CreatedBy` tag. The AWS managed policy for cross-account distribution lets Image Builder tag the AMI copy but not the snapshot behind it, which left snapshots behind in the receiving accounts. The distribution role in each account has an extra permission to tag snapshots, defined in [aws-account-infrastructure](https://github.com/wellcomecollection/aws-account-infrastructure/tree/main/modules/account_roles/image-builder) alongside the Recycle Bin rules and the role that lets the lifecycle policy delete copies in that account.

### Limits

- A recipe version that produced only one build keeps that build until it is deleted by hand.
- AMIs that these pipelines did not build are outside the policy.
