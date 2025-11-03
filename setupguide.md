🧠 Ansible Docker Lab Setup Guide

This guide walks you through setting up a complete Ansible lab environment using Docker containers as managed nodes.
You’ll configure SSH access, Ansible inventory, and a basic playbook to automate tasks across containers.

⚙️ Prerequisites

Make sure you have these installed on your host machine:

Docker

Ansible

OpenSSH (for SSH key generation and access)

🧩 Step 1: Create Project Structure
mkdir ansible-lab && cd ansible-lab


Inside this folder, you’ll manage:

ansible-lab/
├── ansible.cfg
├── hosts
├── playbooks/
│   └── site.yml

🐳 Step 2: Launch Containers

Run two Ubuntu containers that will act as Ansible managed nodes:

docker run -d --name ansible_client1 --hostname client1 ubuntu:latest sleep infinity
docker run -d --name ansible_client2 --hostname client2 ubuntu:latest sleep infinity


Enter each container and install SSH:

docker exec -it ansible_client1 bash
apt update && apt install -y openssh-server python3
service ssh start
exit

docker exec -it ansible_client2 bash
apt update && apt install -y openssh-server python3
service ssh start
exit

🔑 Step 3: Configure SSH Access

On your host machine:

ssh-keygen -t rsa


Copy your SSH key into each container:

docker cp ~/.ssh/id_rsa.pub ansible_client1:/root/.ssh/authorized_keys
docker cp ~/.ssh/id_rsa.pub ansible_client2:/root/.ssh/authorized_keys


Then restart SSH inside each container:

docker exec -it ansible_client1 service ssh restart
docker exec -it ansible_client2 service ssh restart

🌐 Step 4: Get Container IPs
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' ansible_client1
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' ansible_client2


Note down the IPs (for example, 172.17.0.2 and 172.17.0.3).

🗂️ Step 5: Configure Ansible Files

hosts

[containers]
172.17.0.2 ansible_user=root ansible_python_interpreter=/usr/bin/python3
172.17.0.3 ansible_user=root ansible_python_interpreter=/usr/bin/python3

[all:vars]
ansible_ssh_private_key_file=/home/saeed/.ssh/id_rsa


ansible.cfg

[defaults]
inventory = ./hosts
remote_user = root
host_key_checking = False
deprecation_warnings = False
retry_files_enabled = False

🧠 Step 6: Test Connection
ansible containers -m ping


Expected output:

172.17.0.2 | SUCCESS => { "ping": "pong" }
172.17.0.3 | SUCCESS => { "ping": "pong" }

🧰 Step 7: Create and Run a Playbook

playbooks/site.yml

---
- name: Manage containers
  hosts: containers
  become: yes
  tasks:
    - name: Update all packages
      apt:
        update_cache: yes
        upgrade: yes

    - name: Install useful tools
      apt:
        name:
          - curl
          - vim
          - git
          - net-tools
        state: present


Run it:

ansible-playbook playbooks/site.yml

✅ Step 8: Verify Results

You should see:

PLAY RECAP
172.17.0.2 : ok=3 changed=1 failed=0
172.17.0.3 : ok=3 changed=1 failed=0

🎯 Final Output

You’ve successfully:

Built Docker containers as Ansible nodes

Configured SSH key authentication

Connected via inventory

Deployed and executed an automation playbook

This setup gives you a fully functional local Ansible environment perfect for testing, learning, and experimenting with automation.