# AWS VPC Intrusion Detection & Automated Response Lab ("Cloud Bank")

An isolated AWS cloud security lab demonstrating end-to-end SSH brute-force detection, centralized log ingestion via CloudWatch Logs and CloudTrail, real-time SNS alerting, and automated IP containment using Fail2ban.

## Video Walkthrough
* **Lab Demo Walkthrough (7 mins):** [Watch the end-to-end attack simulation, SNS alerting & Fail2ban containment demo](https://drive.google.com/file/d/1-mv9LSACK5Uxe6-HscFIEDFRDUllZyG2/view?usp=sharing)

## Architecture Overview
![AWS Security Architecture](./architecture/cloudarchitecture.png.png)

* **Network Segmentation:** Custom AWS VPC separating a public subnet (isolated testing EC2, Internet Gateway, NAT Gateway) from a private subnet housing the target Ubuntu server.
* **Zero Public SSH Exposure:** Administrative access managed through **AWS Systems Manager Session Manager** (IAM + MFA) with no inbound SSH open to the public internet.
* **Centralized Telemetry & Governance:** Ubuntu authentication logs (`/var/log/auth.log`) shipped to **Amazon CloudWatch Logs** (`/cloudbank/bank_server/auth`), alongside **AWS CloudTrail** API auditing to an encrypted S3 bucket.
* **Real-Time Alerting & Automated Containment:** CloudWatch metric filters (`FailedPasswordCount`) connected to an **Amazon SNS** email topic for immediate notification, paired with host-level **Fail2ban** rules to automatically ban offending IPs.

---

## Lab Workflow & Evidence

### 1. CloudWatch Agent & Log Telemetry Verification
Configured the Amazon CloudWatch Agent (`eu-north-1`) on the target Ubuntu server to ship `/var/log/auth.log` events into the custom `/cloudbank/bank_server/auth` log group and verified endpoint connectivity.

* **Connectivity & `logger` Test:**
  ![CloudWatch Connectivity Test](./evidence/02-cloudwatch-connectivity-test.png.png)
* **CloudWatch Log Group & Active Stream:**
  ![CloudWatch Log Group](./evidence/03-cloudwatch-log-group.png%20(2).png)
* **CloudWatch Agent Configuration:**
  ![CloudWatch Agent Configuration](./configs/cloudwatch-agent-config.png.png)

  

### 2. Simulated Brute-Force & Centralized Log Ingestion
Temporarily enabled password authentication strictly inside the isolated private subnet to evaluate authentication telemetry against repeated SSH login attempts.

![CloudWatch Brute Force Logs](./evidence/04-cloudwatch-brute-force-logs.png.png)

### 3. CloudWatch Metric Alarm & Amazon SNS Alerting
Created a metric filter tracking `FailedPasswordCount` under the `SSHSecurity` namespace and attached a CloudWatch Alarm (`SSH-BruteForce-Attack`, threshold `>= 1` within 5 minutes) to trigger an immediate SNS email alert.

* **CloudWatch Metric Alarm Configuration:**
  ![CloudWatch Metric Alarm](./evidence/05-cloudwatch-metric-alarm.png.png)
* **Amazon SNS Email Notification:**
  ![SNS Email Alert](./evidence/06-sns-email-alert.png.png)

### 4. Automated Containment with Fail2ban
Configured Fail2ban (`sshd` jail) to monitor `systemd` SSH authentication units and automatically ban offending source IPs after repeated failures.

![Fail2ban Ban Verification](./evidence/01-fail2ban-ban-verification.png.png)

---

## Repository Structure

```text
aws-ssh-intrusion-detection-lab/
├── README.md                                  # Main lab walkthrough, architecture & findings
├── architecture/
│   └── vpc-security-architecture.png          # High-resolution AWS VPC & detection diagram
├── configs/
│   └── lab-configurations.md                  # CloudWatch Agent, metric filter & Fail2ban settings
└── evidence/
    ├── 01-fail2ban-ban-verification.png       # Fail2ban status & active SSH jail IP ban log
    ├── 02-cloudwatch-connectivity-test.png    # Endpoint connectivity & logger test verification
    ├── 03-cloudwatch-log-group.png            # Custom /cloudbank/bank_server/auth log group
    ├── 04-cloudwatch-brute-force-logs.png     # Ingested SSH authentication failure stream
    ├── 05-cloudwatch-metric-alarm.png         # SSH-BruteForce-Attack CloudWatch metric alarm
    └── 06-sns-email-alert.png                 # Real-time Amazon SNS email alert notification

```

## Summary of Controls & Outcomes

| Security Layer | AWS Service / Linux Tool | Observed Result |
| :--- | :--- | :--- |
| **Access Control** | AWS SSM Session Manager + Security Groups | Administrative access restricted without exposing port 22 publicly. |
| **Log Ingestion** | `auth.log` + CloudWatch Agent + CloudTrail | Authentication events streamed to `/cloudbank/bank_server/auth` in real time. |
| **Detection & Alerting** | CloudWatch Metric Filter + Alarm + SNS | Automated email alert delivered upon `SSH-BruteForce-Attack` alarm trigger. |
| **Active Mitigation** | Fail2ban (`sshd` jail) | Offending IP (`10.0.11.150`) automatically banned after threshold breach. |

---

## Key Security Takeaways
1. **Enforce Key-Based Authentication:** Disabling `PasswordAuthentication` in `/etc/ssh/sshd_config` prevents password brute-force attempts at the SSH protocol level.
2. **Defense-in-Depth:** Combining host-level blocking (Fail2ban) with centralized cloud logging (CloudWatch + CloudTrail) preserves forensic evidence even if an instance is compromised or terminated.
3. **Post-Lab Cleanup:** Hardened SSH configuration back to key-only access and decommissioned lab NAT/Gateway resources to prevent ongoing AWS charges.

## Project Limitations
* **Single-Host Scope:** Fail2ban bans malicious IPs locally on the target EC2 instance (`iptables`/`ufw`), meaning the block does not automatically propagate to other instances or the VPC perimeter.
* **Single-IP Attack Simulation:** The lab simulated brute-force traffic from a single source IP (`10.0.11.150`), which does not test distributed, low-and-slow credential stuffing across rotating IP addresses.
* **Manual Infrastructure Provisioning:** The VPC, subnets, EC2 instances, and CloudWatch alarms were configured manually through the AWS Console rather than via Infrastructure-as-Code (IaC), making repeatable environment teardown and redeployment slower.
* **Alert-Only Cloud Workflow:** The SNS notification alerts an administrator via email, requiring human intervention to update network-level rules rather than triggering automated cloud-level containment.

---

## Future Improvements & Roadmap
* **Automated Perimeter Containment (AWS Lambda + Network ACLs):** Connect the `SSH-BruteForce-Attack` SNS topic to an **AWS Lambda** function that parses the offending IP from CloudWatch Logs and automatically adds a `DENY` rule to the subnet **Network ACL (NACL)** or **AWS WAF** for VPC-wide blocking.
* **Infrastructure-as-Code (Terraform):** Refactor the entire VPC, IAM roles, EC2 instances, CloudWatch metric filters, and SNS topics into reusable **Terraform** modules for one-command provisioning and teardown.
* **Threat Detection Enrichment (Amazon GuardDuty):** Enable **Amazon GuardDuty** to automatically detect `UnauthorizedAccess:EC2/SSHBruteForce` findings using AWS threat intelligence without relying solely on custom regex metric filters.
* **SIEM Integration & Dashboards:** Forward CloudWatch Logs and CloudTrail events into **Amazon OpenSearch** (or a lightweight Wazuh/ELK stack) to build visual correlation dashboards across multiple hosts.
