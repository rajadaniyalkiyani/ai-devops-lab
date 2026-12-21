# AWS Notes

## IAM (Identity and Access Management)

IAM controls **who** can access **what** in AWS.

**Topics covered**

- Create a user
- **LPP** (Least Privilege Principle): give only the permissions that are needed
- Log in with the new user and change the root password
- Access Key ID and Secret Access Key
- Create a group and add a user to a group

**Notes**

- Avoid using the root account for daily work. Create IAM users and attach policies.
- **Access Key ID + Secret Access Key** are used by the AWS CLI/SDK. Never commit them to GitHub.
- Attach permissions to **groups**, then add users to groups. This is easier to manage.

## EC2 (Elastic Compute Cloud)

EC2 gives you virtual machines (instances) in the cloud.

**AMI (Amazon Machine Image)**: a template used to launch an instance (OS + software).

- OS options: Linux, Windows
- Linux flavours: Debian, Red Hat, Ubuntu
- Allow **port 22** (SSH) for Linux instances
- Windows instances are accessed with **RDP** (port 3389)

**Instance states**

`pending` → `running` → `stopping` → `stopped` → `shutting-down` → `terminated`

**Key pair**: created at launch (`.pem` file). It is your access key to connect to the instance.

**Other topics**

- **Instance Termination Protection**: prevents accidental termination.
- Console navigation and load balancing (see [ELB](#elb-elastic-load-balancer)).
- **Snapshot of instance → AMI**: create an AMI from a running instance, then launch a new instance from that AMI and access it with its **new IP**.

**Web traffic**

- Web traffic travels through **port 80** (HTTP)
- Secure traffic travels on **port 443** (HTTPS)

## AWS CLI & SSH access

Connect to a Linux instance:

```bash
chmod 400 ~/Downloads/My-Linux.pem
ssh -i ~/Downloads/My-Linux.pem ubuntu@<PUBLIC_IP>
```

- `chmod 400` is required, otherwise SSH rejects the key as "too open".
- Default username: `ubuntu` for Ubuntu AMIs, `ec2-user` for Amazon Linux.

Windows instance: connect using **RDP** (Remote Desktop) with the decrypted administrator password.

Configure the AWS CLI with your IAM user's keys:

```bash
aws configure
# AWS Access Key ID, Secret Access Key, region, output format
```

## EBS (Elastic Block Store)

EBS is block storage (a virtual disk) for EC2.

**Topics covered**

- Change (modify) the size/type of a volume
- Attach a separate volume to an instance
- Check it through commands, then detach it

```bash
lsblk                          # see the new attached disk (e.g. xvdf / nvme1n1)
sudo mkfs -t ext4 /dev/xvdf    # format (only for a new, empty volume!)
sudo mkdir /data
sudo mount /dev/xvdf /data     # mount it
df -h                          # verify
sudo umount /data              # unmount before detaching
```

> A volume must be in the **same Availability Zone** as the instance to attach it.

## Elastic IP (EIP)

A **static public IPv4 address**. A normal public IP changes when you stop/start an instance; an Elastic IP stays the same until you release it.

## Security Groups

A virtual **firewall** for instances.

- Controls **inbound** (and outbound) traffic by port, protocol and source IP.
- Example inbound rules: SSH 22, HTTP 80, HTTPS 443.
- Security groups are **stateful** (return traffic is automatically allowed).

## Lifecycle Manager

Amazon Data Lifecycle Manager **automates the creation, retention and deletion** of EBS snapshots/AMIs on a schedule (e.g. daily backups, keep the last 7).

## ELB (Elastic Load Balancer)

Distributes incoming traffic across multiple targets (instances) for availability and scale.

| Type | Works at | Use |
|------|----------|-----|
| **Application Load Balancer (ALB)** | Layer 7 (HTTP/HTTPS) | Web apps, path/host-based routing |
| **Network Load Balancer (NLB)** | Layer 4 (TCP/UDP) | High performance, low latency |

- **Target Group**: the set of instances the load balancer sends traffic to (with health checks).
- **ARN**: the unique Amazon Resource Name of a resource (e.g. a target group or load balancer).

## ASG (Auto Scaling Group)

Automatically adds or removes instances based on demand.

**Components**

- **Launch Template**: defines what to launch (AMI, instance type, key pair, security group)
- **Target Group** attached to a load balancer
- **Threshold**: scaling trigger (e.g. scale out when CPU > 70%)
- Min / desired / max instance counts

[⬅ Back to main README](../README.md)
