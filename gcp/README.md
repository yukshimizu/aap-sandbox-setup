# Google Cloud

## Environment to be set up

- Single custom-mode VPC
- Single regional subnet
- Single ingress firewall rule
- Single Ansible Automation Platform

## Playbooks

|Name|Role Used|Description|
|:---|:---|:---|
|`create_networks.yml`|N/A|Create required GCP network resources.|
|`delete_networks.yml`|N/A|Delete GCP resources created by `create_networks` playbook.|
|`create_aap_vm.yml`|[roles.aap](../roles/aap/README.md)|Create a Compute Engine VM and set up Ansible Automation Platform.|
|`delete_aap_vm.yml`|N/A|Delete the VM created by `create_aap_vm` playbook.|

## Prerequisites

### Basic requirements for Ansible
Any control node:
- ansible core 2.18+

Ansible collections:
- google.cloud
- redhat.rhel_system_roles

Install the Python dependencies in the same environment as Ansible and run the collection install from the repository root. Please refer to [Google Cloud collection requirements](https://docs.ansible.com/ansible/latest/collections/google/cloud/gcp_compute_instance_module.html#requirements) for more details.

```
# pip3 install google-auth requests
```

### Google Cloud project and authentication

Create the project manually, link billing and enable the Compute Engine API before running the playbooks. The project must permit an external IPv4 address and instance metadata SSH keys. The Ansible identity needs permission to manage the sandbox's Compute Engine resources and use the selected RHEL image. [Compute Engine authentication](https://cloud.google.com/compute/docs/authentication) · [Metadata-managed SSH](https://cloud.google.com/compute/docs/instances/ssh#metadata-managed-ssh-connections)

Set up Application Default Credentials on your control node.

```
$ gcloud auth application-default login
```

### Environment variables

Set the ID of the existing project on your control node.

```
$ export GCP_PROJECT=your-gcp-project-id
```

### ansible.cfg and inventory

Set `remote_user` in [ansible.cfg](ansible.cfg) to match `gcp_ssh_user` for inventory-based SSH commands. Set `private_key_file` to the private key that matches `gcp_ssh_public_key_path`.

```
[defaults]
remote_user = labuser
private_key_file = /path_to/private_key_file
```

In [gcp_compute.yml](inventory/gcp_compute.yml), set `projects` and `zones` to match `GCP_PROJECT` and `gcp_zone`. If you change the `purpose` or `aap_vm_type` values, update the inventory filters to match.

### RHEL image and AAP installer

Obtain Red Hat Cloud Access to an x86_64 RHEL 9 BYOS image and download the containerized AAP setup archive to the control node. Sign in to the Google Cloud CLI with the account that has image access to list the available images. Please refer to [Create a VM using a RHEL BYOS image](https://docs.cloud.google.com/compute/docs/instances/create-rhel-byos-vm#understanding-rhel-byos-projects) for more details.

```
$ gcloud compute images list --project=rhel-byos-cloud --filter='name~^rhel-9'
```

## Usage

### Create required network resources

Set these variables in [group_vars/all.yml](group_vars/all.yml). The playbook derives the subnet region from `gcp_zone`. Replace the example CIDR with the trusted IPv4 ranges for your Ansible controller and AAP clients. The ingress rule allows TCP ports 22, 80, 443 and 27199 from those ranges.

```
gcp_zone: asia-northeast1-b
gcp_vpc_name: aap-sandbox
gcp_subnet_name: aap-sandbox-subnet
gcp_subnet_cidr: 10.2.1.0/24
gcp_firewall_name: aap-sandbox-ingress
gcp_network_tag: aap-sandbox
gcp_ingress_source_ranges:
  - 203.0.113.10/32
```

From the repository root, create the network.

```
$ cd gcp
$ ansible-playbook create_networks.yml
```

### Create Ansible Automation Platform

Keep the network settings from the previous step and set these VM and installer variables in [group_vars/all.yml](group_vars/all.yml).

```
gcp_ssh_user: labuser
gcp_ssh_public_key_path: /path_to/public_key_file
gcp_aap_image: projects/rhel-byos-cloud/global/images/rhel-9-byos-v20261215
gcp_aap_machine_type: e2-standard-4
gcp_aap_boot_disk_gb: 100

aap_vm_name: aap01
aap_vm_type: aap
purpose: demo
```

The playbook prompts for these variables at runtime. See the [roles.aap](../roles/aap/README.md) for installation details.

| Variable | Value |
| :--- | :--- |
| `rhsm_username` | Red Hat login name |
| `rhsm_passwd` | Red Hat login password |
| `aap_admin_passwd` | AAP admin password |
| `aap_pg_passwd` | AAP PostgreSQL password |

From `gcp`, run the VM playbook after creating the network.

```
$ cd gcp
$ ansible-playbook create_aap_vm.yml
```

Open `https://EXTERNAL_IP` using the public IP shown by the playbook after installation completes. To retry installation, rerun the VM playbook with the same settings while the sandbox VM is running.

### Discover the VM

From `gcp`, list the sandbox VMs or verify that Ansible can connect. If you changed the VM type label, use the corresponding inventory group.

```
$ ansible-inventory --graph
$ ansible tag_type_aap -m ansible.builtin.ping
```

### Clean up the environment

From `gcp`, delete the VM before deleting the network resources. Use the same project and resource settings as when you created the sandbox.

```
$ ansible-playbook delete_aap_vm.yml
$ ansible-playbook delete_networks.yml
```
