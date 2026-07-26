# Dynamic AWS Infrastructure Automation Pipeline

A production-grade Infrastructure as Code (IaC) and Configuration Management pipeline built from scratch inside Linux (WSL Ubuntu). This project demonstrates how to provision cloud architecture dynamically using **Terraform** and automatically configure the application layer using **Ansible** over secure SSH connections.

## 🛠️ Architecture & Communication Flow

Instead of relying on brittle, hardcoded static IP addresses, this pipeline leverages live cloud metadata to discover and configure target nodes dynamically:

1. **Provisioning**: `terraform apply` fires an HTTPS request to the AWS API, creating a secure environment and booting an Amazon Linux 2023 EC2 instance tagged with `Role = webserver`.
2. **Dynamic Discovery**: Ansible uses the `amazon.aws.aws_ec2` plugin backed by the Python `boto3` SDK to query the live cloud. It discovers the target server's dynamic IP address solely by scanning for that specific resource tag.
3. **Configuration**: Ansible opens an encrypted **SSH connection** using a secure local private key (`~/.ssh/kamo.pem`). Running with `sudo` privileges, it invokes the native `dnf` package manager to install Nginx, updates the web configurations, and spins up a custom landing page.

---

## 📸 Deployment Proof & Verification

<img src="./ADeveloper.png" width="800">

### 1. Live AWS Infrastructure
The EC2 instance running live on AWS, correctly stamped with the custom resource tags used by the dynamic inventory tracker.

<img src="./Screenshot (1361).png" width="800">

### 2. Ansible Playbook Execution
The successful terminal output showing the agentless configuration management executing smoothly over SSH with no failed tasks.

<img src="./Screenshot (1362).png" width="800">

### 3. Production Web Application
The verified landing page serving live traffic over HTTP (Port 80) via the public AWS IPv4 address.

<img src="./Screenshot (1363).png" width="800"> 

### 4. Automated Resource Teardown
Running `terraform destroy` to cleanly wipe out all provisioned architecture, enforcing cloud cost optimization and avoiding environment sprawl.

*Drop your terraform destroy screenshot here*
<img src="./Screenshot (1364).png" width="800">

---

## 🚀 How to Run This Project Local

### Prerequisites
* Windows Subsystem for Linux (WSL Ubuntu)
* Terraform CLI installed
* Ansible Core installed with AWS plugins:
  ```bash
  pipx inject ansible-core boto3 botocore
  ansible-galaxy collection install amazon.aws --force
  ```
* Valid AWS Access Keys exported locally via `aws configure`

### Execution Sequence
1. Clone the project directory and move your secure private key pair to `~/.ssh/kamo.pem` (Ensure permissions are locked down with `chmod 400`).
2. Deploy the cloud resources:
   ```bash
   terraform init
   terraform apply -auto-approve
   ```
3. Run the automated configuration management layer:
   ```bash
   ansible-playbook -i aws_ec2.yml deploy.yml --private-key=~/.ssh/kamo.pem
   ```
4. Clean up the infrastructure instantly when finished:
   ```bash
   terraform destroy -auto-approve
   ```
