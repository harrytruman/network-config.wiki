# Starting From Scratch

1. Download Tower
* Tower Downloads: https://releases.ansible.com/ansible-tower/setup-bundle/
* Latest: https://releases.ansible.com/ansible-tower/setup-bundle/ansible-tower-setup-bundle-latest.tar.gz

2. Choose your flavor of virtualization. I use VirtualBox:
* https://www.virtualbox.org/wiki/Downloads

3. Download a RHEL install DVD and provision a server configured with only packages. NO GUI!
* RHEL8.3 (latest): https://access.redhat.com/downloads/content/479/ver=/rhel---8/8.3/x86_64/product-software

3. SSH and login to your new RHEL system. Register RHEL, attach a valid subscription, refresh the YUM cache, and then install Ansible and Git:

```
subscription-manager register --username={{ rhn_username }} --password={{ rhn_password }}
subscription-manager attach
subscription-manager repos --enable ansible-2.10-for-rhel-8-x86_64-rpms
subscription-manager refresh

yum -v clean expire-cache metadata
yum clean all
yum repolist
yum install git ansible -y
```

4. With Ansible installed, this repo will finish prepping your RHEL 7/8 OS. And then it will download, install, and configure Tower with:
https://github.com/harrytruman/ansible-tower

4. Download Tower repo and run the playbook:
```
git clone git@github.com:harrytruman/ansible-tower.git
cd ansible-tower
ansible-playbook tower-setup.yml
```

When the role finishes running Tower will be configured with:
* And Organization, Team, and Users
* A Project, Inventory, and Credential
* A job to automatically perform fact collection

--------------

## Tower Tools and Utilities

1. [Tower Configuration](https://github.com/redhat-cop/tower_configuration/tree/devel/roles)

2. [Tower Utilities](https://github.com/redhat-cop/tower_utilities/tree/devel/roles)

3. [Tower Export](https://github.com/redhat-cop/tower_configuration/tree/devel/playbooks/tower_configs_export_model)

4. [HA/DR - Streaming Replication](https://github.com/redhat-cop/automate-tower-ha-dr)

### Networking Resources

Getting Started:
1. [Intro to Ansible Networking])https://github.com/harrytruman/network-config)

2. [Facts Collection and Config Parsing](https://github.com/harrytruman/facts-machine)

3. [Network Automation GitHub](https://github.com/network-automation)

#### Docs

1. [Ansible Docs](https://docs.ansible.com/ansible/latest/network/index.html)
2. [Ansible Network OS](https://github.com/ansible/ansible/blob/devel/docs/docsite/rst/network/user_guide/platform_index.rst)
3. [OpenConfig Data Model](https://www.openconfig.net/projects/models/)

### Linux
1. [Linux System Roles](https://github.com/linux-system-roles)

### Support

1. [Tower Troubleshooting and Support](https://access.redhat.com/articles/3344101)

### Training
1. [Tower Workshops](https://ansible.github.io/workshops/)

## Books

1. [Never Split the Difference](https://www.goodreads.com/book/show/26156469-never-split-the-difference)
2. [The Open Organization](https://www.goodreads.com/book/show/23258978-the-open-organization)

## Other Good Stuff

1. [How to Be a Good Speaker](https://youtu.be/Unzc731iCUY)