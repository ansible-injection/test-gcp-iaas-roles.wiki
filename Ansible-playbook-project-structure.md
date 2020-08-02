If you are using Ansible playbooks, use below structure as skeleton.


- hosts (static inventory) or inventory.gcp.yaml (dynamic inventory). Click for [more](https://github.com/ansible-injection/ansible-gcp-iaas/wiki/Ansible-Inventory-Management-in-GCP)
- provision.yaml (infrastructure provisioning)
- configuration.yaml (infrastructure/application configuration i.e. Package installations, Move stages from dev to prod etc.)
- deployment.yaml (application deployment i.e blue/green deployment etc.)