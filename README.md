# ansible-lab

# AWS IAM User & Role Management with Ansible

This project automates the creation and management of AWS IAM users using Ansible.
It supports role-based access control by mapping users to predefined IAM groups.

---

## 📌 Features

- Create multiple IAM users automatically
- Assign users to access roles (read_only, full_access, admin)
- Map roles to existing IAM groups
- Enforce password reset on first login
- Idempotent execution (safe to re-run)
- Centralized user and role management via YAML files

---

## 📁 Project Structure

ansible-project/
├── playbooks/
│ └── users.yml
├── global_vars/
│ ├── iam_users.yml
│ └── iam_roles.yml
└── README.md


---

## ⚙️ Prerequisites

- Ansible 2.15+
- Python 3.9+
- AWS CLI configured (`aws configure`)
- boto3 and botocore installed
- IAM user with sufficient permissions

### Required AWS Permissions

The AWS user running this playbook must have:

iam:CreateUser
iam:CreateLoginProfile
iam:AddUserToGroup
iam:GetUser
iam:GetGroup
iam:ListGroups


---

## 🔐 AWS Authentication

Configure AWS credentials before running:

```bash
aws configure

Or use an IAM Role when running on EC2.

🧩 Configuration
1️⃣  Define Role → Group Mapping

Edit global_vars/iam_roles.yml:

iam_roles:

  read_only:
    - CLOUDSEE-readonlyVSZAccess

  full_access:
    - VSZ_User_Password_AccessKey

  admin:
    - Admins

Note: All groups must already exist in AWS.

2️⃣  Define Users

Edit global_vars/iam_users.yml:

iam_users:

  - username: user1@example.com
    role: full_access

  - username: user2@example.com
    role: read_only

▶️  Usage
Run the playbook:

ansible-playbook playbooks/users.yml


Dry run (no changes):

ansible-playbook playbooks/users.yml --check


Verbose mode (debug):

ansible-playbook playbooks/users.yml -vvv
