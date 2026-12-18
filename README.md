# aap-sandbox-setup
This repo includes ansible playbooks and roles for setting up a sandbox environment of [Ansible Automation Platform (AAP)](https://www.redhat.com/en/technologies/management/ansible) on public cloud platform. The sandbox AAP is deployed as [container growth topology](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.7/plan-ref_cont_a_env_a) in a single VM for demo purpose.

## Project structure
|Directory           |Description|
|:-------------------|:----------|
|[aws](aws/README.md)|Playbooks for deployng on AWS.|
|[azure](azure/README.md)|Playbooks for deployng on Azure.|
|[gcp](gcp/README.md)|Playbooks for deploying on Google Cloud.|
|roles               |Shared roles used by above playbooks.|

### Roles
|Name                |Description|
|:-------------------|:----------|
|[aap](roles/aap/README.md)|A role to create an Ansible Automation Platform.|


## Required subscriptions
Basically, the demo environment requires to get access to Red Hat gold image, so you must have a matching Red Hat product subscription and must connect their cloud provider accounts to Red Hat.
Please refer to the [Deploy RHEL instances in a public cloud](https://docs.redhat.com/en/documentation/subscription_central/1-latest/administer-console_con_red_hat_cloud_access_program_overview) or Cloud Sources on [cloud.redhat.com](https://cloud.redhat.com/) as described in [Red Hat Cloud Access program overview](https://www.redhat.com/en/technologies/cloud-computing/cloud-access).

- AWS - [Using gold images on Amazon Web Services (AWS)](https://docs.redhat.com/en/documentation/subscription_central/1-latest/administer-console_assembly_using_gold_images_on_aws)
- Azure - [Using gold images on Azure](https://docs.redhat.com/en/documentation/subscription_central/1-latest/administer-console_assembly_using_gold_images_on_azure)
- Google Cloud - [Using gold images on Google](https://docs.redhat.com/en/documentation/subscription_central/1-latest/administer-console_assembly_using_gold_images_on_google) or [Create a VM using a RHEL BYOS image](https://docs.cloud.google.com/compute/docs/instances/create-rhel-byos-vm)

Required subscriptions:
- Red Hat Enterprise Linux for x86_64
- Red Hat Ansible Automation Platform Subscription