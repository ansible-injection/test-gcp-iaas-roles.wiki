Some of my thoughts. Because Ansible and build tools, k8s have intersections.

- For the _continuous delivery_, You should have CI machine w/ ansible installed. CI pipeline works as trigger for Ansible playbooks. Orchestration should be handled by Ansible.
- Some intersections w/ Ansible's deployment and Build tool (gradle) which handles docker image creation automatically. But Ansible is still valid for build images (in may be some cases), and push it to image repositories etc.
- If you are using k8s, most parts of the _configuration_ and _deployment_ will be handled by k8s, too!