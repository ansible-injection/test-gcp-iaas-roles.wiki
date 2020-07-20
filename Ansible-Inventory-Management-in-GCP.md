You can use either _static_ or _dynamic_ inventory management in Ansible.
The process is not flawless for GCP.

- Static inventory
    - Edit `hosts` file, manually. Use network Tags in GCP to draw the architecture.
    - Add, ` -i hosts` in you commands
        - This still needs `ansible.cfg` and remote_user values for GCP
- Dynamic inventory
    - To see the inventory, Run `ansible-inventory -i inventory.gcp.yaml --list --export  --output output `
    - Run `ansible-playbook configuration.yaml -i inventory.gcp.yaml` as parameter to define inventory where necessary.
        - This still needs `ansible.cfg` and remote_user values for GCP