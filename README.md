⚡ Ansible Docker Lab

A hands-on Ansible lab setup built with Docker containers to simulate real-world automation environments.
You’ll learn how to manage multiple containers using Ansible — from SSH setup to executing playbooks seamlessly.

🧠 What You’ll Learn

Configure Ansible for automation inside Docker

Set up SSH key-based authentication

Build and manage multiple nodes

Run playbooks to install and update packages

🧩 Project Structure
ansible-lab/
├── ansible.cfg
├── hosts
├── playbooks/
│   └── site.yml
├── setup_guide.md
└── README.md

🚀 Quick Start

1️⃣ Clone the repo

git clone https://github.com/<your-username>/ansible-lab.git
cd ansible-lab


2️⃣ Launch containers

docker run -d --name ansible_client1 ubuntu:latest sleep infinity
docker run -d --name ansible_client2 ubuntu:latest sleep infinity


3️⃣ Run Ansible

ansible containers -m ping
ansible-playbook playbooks/site.yml

✅ Output Example
PLAY RECAP
172.17.0.2 : ok=3 changed=1 failed=0
172.17.0.3 : ok=3 changed=1 failed=0

🧰 Tools Used

Ansible

Docker

Ubuntu

Python3

🧾 Reference

For complete setup steps, check 👉 setupguide.md

💡 Author

Saeed Tamboli
🚀 Building automation & DevOps projects one container at a time.