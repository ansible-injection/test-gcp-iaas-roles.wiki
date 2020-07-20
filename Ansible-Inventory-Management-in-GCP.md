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


### Sample inventory.gcp.yaml file
```
# dynamic GCP inventory management
plugin: gcp_compute
projects:
  - sandbox-236618
auth_kind: serviceaccount
service_account_file: ~/.ssh/ansible-sandbox-236618-5fd34807ceb2.json
filters: []   # can be used to filter by network tags 
keyed_groups:
  # Create groups from GCE labels
  - prefix: gcp
    key: labels
# hostnames:
#   # List host by name instead of the default public ip
#   - name
compose:
  # Set an inventory parameter to use the Public IP address to connect to the host
  # For Private ip use "networkInterfaces[0].networkIP"
  ansible_host: networkInterfaces[0].accessConfigs[0].natIP
```

### Sample ansible.cfg file
```
[defaults]
host_key_checking = False
inventory = hosts
remote_user = tansudasli
private_key_file = ~/.ssh/google_compute_engine

[inventory]
enable_plugins = host_list, script, yaml, ini, auto, gcp_compute
```