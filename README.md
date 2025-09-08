#  Ansible Webserver — My Implementation (VM1 & VM2 on :8080)

This repository contains **my working solution** for the assignment to provision two VMs, deploy a webserver on **port 8080**, and serve distinct pages:

- **VM1 →** `Hello World from SJSU-1`
- **VM2 →** `Hello World from SJSU-2`

I automated everything with **Ansible**:
- Provisioning two **EC2** instances in **us-west-1** (N. California)
- Configuring **NGINX** with a site on **:8080**
- **Deploy**/**Un-deploy** via tags
- **Destroy** resources when done

---

## 📦 Repository layout

```
sjsu-ansible-webserver/
├─ inventory/
│  └─ hosts.ini                  # auto-written after provisioning
├─ host_vars/
│  ├─ vm1.yml                    # sjsu_id: 1
│  └─ vm2.yml                    # sjsu_id: 2
├─ roles/webserver/
│  ├─ tasks/main.yml             # deploy & undeploy (tagged)
│  ├─ handlers/main.yml          # reload nginx
│  ├─ vars/main.yml              # web_port=8080, etc.
│  └─ templates/
│     ├─ index.html.j2           # “Hello World from SJSU-{{ sjsu_id }}”
│     └─ site.conf.j2            # nginx server block on :8080
├─ collections/
│  └─ requirements.yml           # amazon.aws collection
├─ site.yml                      # plays for deploy/undeploy (tags)
├─ aws-provision.yml             # create vm1/vm2 + write inventory
└─ aws-destroy.yml               # terminate instances + cleanup
```

---

## ✅ What I used

- **Ansible** 2.14+
- **amazon.aws** Ansible collection
- **Python venv** (+ `boto3`, `botocore`) for AWS modules
- **AWS CLI** authenticated for **us-west-1**
- An EC2 **key pair** in us-west-1 (or have Ansible create one)

---

## 🚀 Quick start

> I developed and tested on macOS with a Python **virtualenv** to avoid PEP 668 issues.

```bash
# in the project root
ansible-galaxy collection install -r collections/requirements.yml

python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install boto3 botocore
```

> macOS note: for the provisioning play (localhost only), I exported this to avoid an Obj-C fork crash:
```bash
export OBJC_DISABLE_INITIALIZE_FORK_SAFETY=YES
```

---

## 🔑 Key pair (us-west-1)

Create a key or reuse an existing one:

```bash
# create (optional)
aws ec2 create-key-pair --region us-west-1 --key-name sjsu-key   --query 'KeyMaterial' --output text > ~/sjsu-key.pem
chmod 400 ~/sjsu-key.pem

# convenience vars
export KEY_NAME="sjsu-key"
export KEY_PATH="$HOME/sjsu-key.pem"
```

---

## 🏗️ Provision: Create VM1 & VM2 and auto-write inventory

The provisioner:
- Finds the default VPC
- Creates/uses **sjsu-web-sg** (SSH 22 from my IP; HTTP 8080 from anywhere)
- Looks up the latest **Ubuntu 22.04** AMI (SSM) or accepts an override
- Launches **vm1** and **vm2** with public IPs
- Writes `inventory/hosts.ini`

Run:

```bash
# use my venv python for AWS modules (localhost only)
ANSIBLE_PYTHON_INTERPRETER="$(python -c 'import sys; print(sys.executable)')" ansible-playbook aws-provision.yml   -e aws_region=us-west-1   -e key_name="$KEY_NAME"   -e private_key_path="$KEY_PATH"   -e create_keypair=false
```

If the SSM AMI param isn’t available in us-west-1 (gp3), I switched to **gp2** in `aws-provision.yml` and also made the IP/AMI lookups **skippable**:
```yaml
# inside aws-provision.yml
- name: Fetch my public IP (for SSH rule)
  set_fact:
    myip_cidr: "{{ lookup('url', 'https://checkip.amazonaws.com') | trim }}/32"
  when: myip_cidr is not defined

- name: Get Ubuntu 22.04 AMI id via SSM Parameter Store
  set_fact:
    ami_id: "{{ lookup('amazon.aws.aws_ssm', ubuntu_ami_ssm_param, region=aws_region) }}"
  when: ami_id is not defined
```
So I can also run with manual overrides:
```bash
MYIP=$(curl -s https://checkip.amazonaws.com)
AMI_ID=$(aws ec2 describe-images --region us-west-1 --owners 099720109477   --filters "Name=name,Values=ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"             "Name=architecture,Values=x86_64"             "Name=root-device-type,Values=ebs"             "Name=virtualization-type,Values=hvm"   --query 'sort_by(Images, &CreationDate)[-1].ImageId' --output text)

ANSIBLE_PYTHON_INTERPRETER="$(python -c 'import sys; print(sys.executable)')" ansible-playbook aws-provision.yml   -e aws_region=us-west-1   -e key_name="$KEY_NAME"   -e private_key_path="$KEY_PATH"   -e myip_cidr="$MYIP/32"   -e ami_id="$AMI_ID"   -e create_keypair=false
```

After provisioning:
```bash
cat inventory/hosts.ini
```

Optionally pin the remote interpreter (Ubuntu has python3):
```
[web:vars]
ansible_python_interpreter=/usr/bin/python3
```

---

## 🌐 Deploy webservers on :8080

**Important:** unset the localhost interpreter so Ansible doesn’t try to use my venv path on the remote hosts.

```bash
unset ANSIBLE_PYTHON_INTERPRETER

# connectivity test
ansible -i inventory/hosts.ini web -m ping

# deploy nginx and pages
ansible-playbook -i inventory/hosts.ini site.yml --tags deploy
```

Verify:
```bash
curl http://<VM1_IP>:8080
curl http://<VM2_IP>:8080
```
Or open in a browser:
- `http://<VM1_IP>:8080` → “Hello World from SJSU-1”
- `http://<VM2_IP>:8080` → “Hello World from SJSU-2”

---

## 🧹 Un-deploy and Destroy

Un-deploy NGINX + files (VMs remain):
```bash
ansible-playbook -i inventory/hosts.ini site.yml --tags undeploy
```

Terminate EC2 instances (+ cleanup SG, optional key pair):
```bash
# If using venv for boto3, pass interpreter inline (localhost only)
ANSIBLE_PYTHON_INTERPRETER="$(python -c 'import sys; print(sys.executable)')" ansible-playbook aws-destroy.yml -e aws_region=us-west-1
```

> I updated `aws-destroy.yml` to find instances by **Project=SJSU** tag and by **security group** as a fallback, so termination is reliable even if names change.

---

## 🖼️ Screenshots I included in my submission

- `ansible -m ping` success for both hosts
- `ansible-playbook --tags deploy` output
- Browser pages for both VMs on **:8080** (clearly showing SJSU-1 / SJSU-2)
- Repo tree and snippets of `site.yml` + `roles/webserver/tasks/main.yml`
- `ansible-playbook --tags undeploy` output
- (Optional) EC2 console showing vm1/vm2 + the security group with port **8080** open

---

## 🔧 Troubleshooting (what I hit and fixed)

- **PEP 668** when installing boto3/botocore → used a **venv** (`python3 -m venv .venv`).
- **macOS fork crash** on IP lookup → `export OBJC_DISABLE_INITIALIZE_FORK_SAFETY=YES` for the provisioning play only.
- **boto3 not found** → ensured venv active and used `ANSIBLE_PYTHON_INTERPRETER="$(python ...)"` **only** for the localhost provisioning play.
- **Remote tried to use my venv python** → `unset ANSIBLE_PYTHON_INTERPRETER` before talking to the VMs; optionally pinned `/usr/bin/python3` in inventory.
- **`ansible_os_family` undefined on `--tags undeploy`** → added an explicit `setup` (facts) task or `gather_facts: yes` so conditionals work.
- **SSM param not found for gp3 in us-west-1** → switched to **gp2** path or passed `ami_id` manually.

---

## 📃 License / Notes

This is a class assignment project. Use at your own discretion. Feel free to fork and adapt.
