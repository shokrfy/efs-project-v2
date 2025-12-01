# 🏗️ AWS EFS + EC2 Multi-AZ Shared Storage — Documentation (English)

This repository contains a professional, ready-to-use documentation template that explains how to deploy **2 EC2 instances** in different Availability Zones and share an **AWS EFS** file system between them. The documentation is written in clear, professional English and includes placeholders for screenshots you will add as you perform each step.

---

## 📚 What’s included
- `README.md` — The main documentation file (this file). Written as a polished step-by-step guide.
- `images/` — A folder with image placeholders. Replace these placeholders with real screenshots you capture during your deployment.
- `.gitignore` — Standard ignore file for Linux and editor temp files.
- `LICENSE` — MIT license.

---

## 🎯 Goal
Create a simple, maintainable architecture that demonstrates:
- Two EC2 instances placed in different Availability Zones
- An AWS EFS file system mounted by both instances
- Shared storage accessible from both instances via NFS (EFS)

This repo is a documentation-first template: keep it in sync with your actual environment by replacing the placeholder images in `/images` with screenshots after each step.

---

## 📁 Recommended repository structure
```
aws-efs-ec2-setup/
│
├── README.md        # This file — step-by-step English documentation
├── LICENSE          # MIT License
├── .gitignore
└── images/
    ├── 01-architecture-diagram.png
    ├── 02-ec2-launch-screen.png
    ├── 03-ami-selection.png
    ├── 04-instance-type.png
    ├── 05-subnet-selection.png
    ├── 06-security-group-nfs.png
    ├── 07-efs-create.png
    ├── 08-efs-mount-targets.png
    ├── 09-efs-security-group.png
    ├── 10-install-nfs.png
    ├── 11-create-mount-folder.png
    ├── 12-mount-command.png
    ├── 13-write-file.png
    └── 14-read-file.png
```

> **Note:** The `images/` filenames are numbered so they appear in the README in the correct order. Replace each `*.png` with your screenshot and keep the same filename.

---

## 🧭 Documentation (Step-by-step)

### 1) Architecture overview
Describe the target architecture: two EC2 instances in different AZs (e.g., `us-east-1a` and `us-east-1b`) attached to the same VPC and sharing an EFS file system. Add a diagram or screenshot: `images/01-architecture-diagram.png`.

**What to include in the diagram**
- VPC and two Subnets (one per AZ)
- EC2 Instance 1 in Subnet A
- EC2 Instance 2 in Subnet B
- EFS with Mount Targets in both subnets
- Security Group relationships (EC2 <-> EFS using NFS 2049)

---

### 2) Launch the EC2 instances
1. Console: `AWS Console → EC2 → Launch Instance`.
2. Choose AMI: Amazon Linux 2 or Ubuntu 22.04.
3. Choose instance type: `t2.micro` or `t3.micro` (for testing / Free Tier).
4. Network: select the same VPC but **different subnets** for each instance.
   - Instance 1: Subnet in AZ `A` (e.g., `us-east-1a`) — `images/05-subnet-selection.png`.
   - Instance 2: Subnet in AZ `B` (e.g., `us-east-1b`) — `images/05-subnet-selection.png` (or another screenshot).
5. Security Group: allow SSH (22) from your IP, and ensure EFS will be reachable by allowing NFS traffic (2049) from the EC2 SG. Screenshot: `images/06-security-group-nfs.png`.

> Screenshot placeholders:
> - `images/02-ec2-launch-screen.png`
> - `images/03-ami-selection.png`
> - `images/04-instance-type.png`

---

### 3) Create the EFS file system
1. Console: `AWS Console → EFS → Create file system`.
2. Choose the same VPC, and create **Mount Targets** in each AZ/subnet where your EC2 instances live. This ensures low-latency mount from each AZ.
3. Configure the EFS Security Group to allow inbound TCP 2049 from the EC2 instances’ Security Group.

> Screenshot placeholders:
> - `images/07-efs-create.png`
> - `images/08-efs-mount-targets.png`
> - `images/09-efs-security-group.png`

---

### 4) Mount EFS on each EC2 instance
On each EC2 instance run the commands below (example for Amazon Linux 2 / RHEL):

```bash
sudo yum install -y amazon-efs-utils
sudo yum install -y nfs-utils
sudo mkdir -p /mnt/efs
# Replace fs-xxxxxxxx with your EFS File System ID and region
sudo mount -t efs fs-xxxxxxxx:/ /mnt/efs
# alternative NFS v4.1 form
# sudo mount -t nfs4 -o nfsvers=4.1 fs-xxxxxxxx.efs.<region>.amazonaws.com:/ /mnt/efs
```

> Screenshot placeholders:
> - `images/10-install-nfs.png` — package install
> - `images/11-create-mount-folder.png` — mkdir output
> - `images/12-mount-command.png` — the actual mount command / mount output

---

### 5) Verify file sharing (test)
On **Instance 1**:
```bash
echo "Hello from Server 1" | sudo tee /mnt/efs/test.txt
ls -l /mnt/efs/test.txt
```
Screenshot: `images/13-write-file.png`

On **Instance 2**:
```bash
cat /mnt/efs/test.txt
```
Screenshot: `images/14-read-file.png`

If `cat` prints the same content, the EFS share is working correctly between AZs.

---

## ✅ Tips & Best Practices
- Use EFS lifecycle policies to move infrequently accessed files to Infrequent Access (IA) storage class and save costs.
- For production, enable encryption at rest and in transit.
- Use IAM policies and POSIX permissions carefully — EFS is POSIX-compliant.
- Attach CloudWatch metrics and set alarms for throughput and burst credit usage.

---

## 🛠️ Optional: Automation
If you want this deployed automatically, add one of these:
- CloudFormation template
- Terraform configuration
- A Bash script that runs the `mount` commands and prepares the instances

I can add a sample Terraform or CloudFormation template into this repo if you want — tell me which one.

---

## 📜 License
This repository is licensed under the MIT License. See `LICENSE`.

---

## ✨ How to use this repo
1. Clone the repo locally.
2. Run through the steps in `README.md` and take screenshots after each step.
3. Replace each placeholder image in `images/` with the real screenshot and commit.
4. Push to GitHub and add a descriptive repo README and tags/badges if you want.

---

If you want, I can now create a ZIP archive of this repository structure with the README and image placeholders so you can download it and start adding screenshots locally.


---

## Screenshots (placed)

Below are the screenshots taken so far, placed into the document where they best fit. Remaining screenshots you will add later are left as TODO placeholders.

### EC2 launch — instance A (AZ1)

![EC2 Launch A](images/02-ec2-launch-screen.png)

*Caption:* EC2 launch page showing AMI selection, instance type and network settings for instance A.

### EC2 launch — instance B (AZ2)

![EC2 Launch B](images/02-ec2-launch-screen-2.png)

*Caption:* EC2 launch page for instance B (different subnet / AZ).

### Subnet selection (VPC)

![Subnets selection](images/05-subnet-selection.png)

*Caption:* Selected subnets used for EC2 instances and EFS mount targets.

### EC2 security group (ec2-sg)

![EC2 security group - NFS & SSH](images/06-security-group-nfs.png)

*Caption:* `ec2-sg` inbound rules — SSH allowed from your IP and NFS rule prepared.

### EFS created

![EFS created](images/07-efs-create.png)

*Caption:* EFS file system created and available (fs-...).

### EFS mount targets

![EFS mount targets](images/08-efs-mount-targets.png)

*Caption:* Mount targets in each Availability Zone with private IPv4 addresses and assigned security group.

### EFS security group (efs-sg)

![EFS security group inbound rule](images/09-efs-security-group.png)

*Caption:* `efs-sg` inbound rule configured to allow NFS (TCP 2049) from `ec2-sg`.

---

## TODO (placeholders for screenshots you'll add later)

- `images/10-install-nfs.png` — output after installing amazon-efs-utils and nfs-utils on instance(s).
- `images/11-create-mount-folder.png` — `ls -ld /mnt/efs` after creating the mount folder.
- `images/12-mount-command.png` — output of the mount command.
- `images/13-write-file.png` — writing file on instance A.
- `images/14-read-file.png` — reading file on instance B.
- `images/vpc-endpoints.png` — VPC endpoints for SSM (ssm, ssmmessages, ec2messages) when present.

