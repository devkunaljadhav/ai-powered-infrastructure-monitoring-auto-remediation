# AI-Powered Infrastructure Monitoring & Auto-Remediation

[![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws&logoColor=white)](https://aws.amazon.com/)
[![Prometheus](https://img.shields.io/badge/Prometheus-Monitoring-E6522C?logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Grafana](https://img.shields.io/badge/Grafana-Dashboards-F46800?logo=grafana&logoColor=white)](https://grafana.com/)
[![Python](https://img.shields.io/badge/Python-Flask-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**A production-inspired AIOps platform for detecting infrastructure incidents, gathering evidence, using AI for analysis, performing controlled remediation, and reporting recovery in Slack.**

<p align="center">
  <img src="architecture.png" alt="AI-powered infrastructure monitoring architecture" width="100%">
</p>

---

## Project Summary

This project demonstrates an end-to-end Site Reliability Engineering workflow on AWS:

```text
EC2 Infrastructure
        |
        v
Node Exporter + Nginx Exporter
        |
        v
Prometheus + Alert Rules
        |
        v
Alertmanager
        |
        v
Flask AIOps Engine
        |
        +--> Prometheus API
        +--> SSH / Paramiko Evidence Collection
        +--> ChromaDB RAG Runbooks
        +--> OpenAI-Compatible RCA
        +--> Guarded Remediation
        |
        v
Slack Incident Report
```

The platform is designed to reduce manual triage and recovery effort while keeping remediation controlled, auditable, and disabled by default.

---

## Key Capabilities

- AWS EC2 discovery using instance tags
- Real-time host and Nginx metrics
- Prometheus alert lifecycle and Alertmanager routing
- Grafana dashboards and alert visualization
- Flask-based incident webhook
- Live metric, process, memory, disk, service, and journal evidence
- SSH-based remote investigation with Paramiko
- ChromaDB retrieval for operational runbooks
- OpenAI-compatible root cause analysis
- Configurable auto-remediation
- Post-remediation verification and Slack reporting
- systemd service management

---

## Technology Stack

| Category | Technologies |
| --- | --- |
| Cloud | AWS EC2, EC2 instance tags, IAM |
| Operating System | Amazon Linux 2023 |
| Metrics | Prometheus, Node Exporter, Nginx Exporter |
| Visualization | Grafana |
| Alerting | Alertmanager, Slack |
| Incident API | Python, Flask |
| Remote Access | Paramiko / SSH |
| AI and RAG | OpenAI-compatible APIs, ChromaDB |
| Operations | systemd, Bash, Linux |

---

## Repository Structure

| Path | Description |
| --- | --- |
| [`allinoneinstallation.sh`](allinoneinstallation.sh) | Installs Prometheus, Alertmanager, Node Exporter, and Grafana on the monitoring server |
| [`node-exporter.sh.txt`](node-exporter.sh.txt) | Installs and starts Node Exporter on monitored Amazon Linux instances |
| [`Implementation.txt`](Implementation.txt) | Step-by-step implementation and operations guide |
| [`Implementation[FULL].txt`](Implementation[FULL].txt) | Detailed learning guide and resume-oriented project walkthrough |
| [`architecture.png`](architecture.png) | Project architecture diagram |
| [`Screenshoots/`](Screenshoots/) | Deployment and validation screenshots |
| [`LICENSE`](LICENSE) | MIT license |

> The repository contains infrastructure setup scripts and implementation guides. The Flask application, SSH module, inventory, RAG data, and systemd unit are created on the monitoring server by following the implementation guide.

---

## Prerequisites

- AWS account with permission to create and manage EC2 instances
- Amazon Linux 2023 monitoring and target instances
- AWS credentials or an IAM role with EC2 discovery permissions
- Security groups restricted to required monitoring and management networks
- SSH keypair or dedicated SSH key for target investigation
- Slack Incoming Webhook
- OpenAI-compatible API key
- Minimum of 2 vCPU and 4 GB RAM recommended for the lab monitoring server

> Never commit API keys, Slack webhook URLs, private keys, passwords, or infrastructure inventory data to Git.

---

## Quick Start

### 1. Prepare EC2 instances

Launch the monitoring server and one or more Amazon Linux 2023 target servers. Tag monitored targets:

```text
Key: monitor
Value: node_server
```

Allow the monitoring server to reach target TCP ports `9100` and, where used, `9113`.

### 2. Configure Slack

Create a Slack Incoming Webhook and export it only in the monitoring server shell:

```bash
export SLACK_WEBHOOK_URL="https://hooks.slack.com/services/REPLACE_ME"
```

### 3. Install the monitoring stack

```bash
chmod +x allinoneinstallation.sh
./allinoneinstallation.sh
```

The installer configures:

- Prometheus
- Alertmanager
- Node Exporter
- Grafana
- Baseline CPU, memory, disk, and instance alerts
- EC2 tag-based target discovery

### 4. Install Node Exporter on targets

```bash
chmod +x node-exporter.sh.txt
sudo ./node-exporter.sh.txt
```

Verify the local metrics endpoint:

```bash
curl http://localhost:9100/metrics
sudo systemctl status node_exporter --no-pager
```

### 5. Complete the AIOps setup

Follow [`Implementation.txt`](Implementation.txt) for:

- Prometheus and EC2 discovery validation
- Grafana configuration
- Nginx and Nginx Exporter setup
- Alertmanager webhook routing
- Flask AIOps service deployment
- SSH evidence collection
- ChromaDB runbook ingestion
- AI incident analysis
- Safe auto-remediation
- systemd configuration

---

## Service Endpoints

| Service | Default URL |
| --- | --- |
| Prometheus | `http://<monitoring-server-ip>:9090` |
| Alertmanager | `http://<monitoring-server-ip>:9093` |
| Grafana | `http://<monitoring-server-ip>:3000` |
| AIOps health endpoint | `http://<monitoring-server-ip>:5000/` |

Grafana's first-time credentials are `admin/admin`. Change the password immediately after login.

---

## Monitoring Alerts

The baseline configuration includes:

| Alert | Purpose |
| --- | --- |
| `InstanceDown` | Detects an unavailable EC2 target |
| `HighCPUUsage` | Detects sustained CPU utilization |
| `HighMemoryUsage` | Detects sustained memory pressure |
| `HighDiskUsage` | Detects low available filesystem capacity |
| `NginxDown` | Detects an unavailable or unexported Nginx service |

The script uses intentionally visible demo thresholds. Tune warning and critical thresholds for production workloads using historical metrics and service objectives.

---

## AI Incident Workflow

1. Prometheus evaluates alert rules.
2. Alertmanager sends the firing alert to the AIOps webhook.
3. The Flask service validates the payload.
4. Prometheus metrics provide live state.
5. Paramiko collects evidence from the affected host over SSH.
6. ChromaDB retrieves matching troubleshooting runbooks.
7. The AI model produces a grounded RCA and impact assessment.
8. Optional remediation runs only against reviewed allowlists.
9. The service verifies recovery.
10. Slack receives the before-and-after incident report.

---

## Auto-Remediation Safety

Auto-remediation is disabled unless explicitly enabled:

```bash
AUTO_REMEDIATE=false
```

Example remediations documented in the guide include:

- Restarting only an allowlisted service
- Validating Nginx configuration before restart
- Collecting top CPU and memory processes
- Cleaning approved journal or temporary files
- Verifying exporter and service state after an action

Before enabling remediation:

- Start in human-review mode
- Use an infrastructure allowlist
- Use least-privilege SSH and sudo rules
- Preserve rollback procedures
- Add cooldown and retry limits
- Never allow the AI model to generate executable shell commands dynamically
- Review every action and post-action log

---

## Validation Checklist

- Prometheus displays targets as `UP`
- CPU, memory, disk, and network metrics are available
- Alert rules pass `promtool`
- Alertmanager configuration passes `amtool`
- Grafana queries Prometheus successfully
- The AIOps health endpoint responds successfully
- Alertmanager can reach the AIOps webhook
- SSH evidence collection resolves the correct host
- RAG runbooks are retrievable
- Slack receives firing and resolved incidents
- Post-remediation checks show recovery

Useful validation commands:

```bash
sudo promtool check config /etc/prometheus/prometheus.yml
sudo promtool check rules /etc/prometheus/alert.rules.yml
sudo amtool check-config /etc/alertmanager/alertmanager.yml

sudo systemctl status prometheus alertmanager grafana-server node_exporter
sudo journalctl -u aiops -f
```

---

## Screenshot Gallery

<table>
  <tr>
    <td align="center"><img src="Screenshoots/ec2-instances.png" width="420"><br><b>EC2 Instances</b></td>
    <td align="center"><img src="Screenshoots/prometheus.png" width="420"><br><b>Prometheus Alerts</b></td>
  </tr>
  <tr>
    <td align="center"><img src="Screenshoots/prometheus-alerts.png" width="420"><br><b>Prometheus Alert Rules</b></td>
    <td align="center"><img src="Screenshoots/grafana.png" width="420"><br><b>Grafana Dashboards</b></td>
  </tr>
  <tr>
    <td align="center"><img src="Screenshoots/grafana-logs.png" width="420"><br><b>Grafana Logs</b></td>
    <td align="center"><img src="Screenshoots/monetring-server-logs.png" width="420"><br><b>Monitoring Server Logs</b></td>
  </tr>
  <tr>
    <td align="center"><img src="Screenshoots/slack-channel.png" width="420"><br><b>Slack Channel</b></td>
    <td align="center"><img src="Screenshoots/slack-aleart-output.png" width="420"><br><b>Slack Alert Output</b></td>
  </tr>
</table>

---

## Security

- Prefer IAM roles over embedded AWS credentials
- Keep ports restricted through security groups
- Store secrets in protected environment files or a secrets manager
- Set environment files to `chmod 600`
- Use a dedicated, least-privilege SSH account and key
- Never paste credentials into public screenshots or source files
- Rotate any credential that may have been exposed
- Validate webhook payload structure and request size
- Retain audit logs for remediation actions

---

## Troubleshooting

```bash
# Prometheus configuration
sudo promtool check config /etc/prometheus/prometheus.yml
sudo promtool check rules /etc/prometheus/alert.rules.yml

# Alertmanager configuration
sudo amtool check-config /etc/alertmanager/alertmanager.yml
sudo journalctl -u alertmanager -f

# AIOps logs
sudo journalctl -u aiops -f

# Alertmanager API
curl http://localhost:9093/api/v2/alerts

# Service status
sudo systemctl status prometheus alertmanager grafana-server node_exporter aiops
```

If EC2 targets are missing, verify the region, IAM permissions, `monitor=node_server` tag, security group connectivity, and Prometheus EC2 discovery logs.

---

## Cleanup

Before ending the lab:

1. Disable auto-remediation.
2. Rotate or revoke AI API credentials.
3. Rotate or remove Slack webhooks.
4. Remove dedicated SSH keys and authorized keys.
5. Export required dashboards and incident logs.
6. Terminate EC2 instances and remove unused security groups, volumes, IAM resources, and snapshots.

---

## Resume Highlights

- Built an AWS EC2 observability platform with Prometheus EC2 discovery, Node Exporter, Grafana, and Alertmanager
- Integrated Alertmanager incidents with a Flask AIOps engine
- Implemented SSH-based Linux evidence collection
- Applied ChromaDB RAG to retrieve operational runbooks
- Added evidence-grounded AI root cause analysis
- Designed controlled remediation and post-action verification
- Delivered structured operational reports to Slack
- Applied SRE concepts including alert lifecycle, RCA, recovery verification, and MTTR reduction

---

## Author

**Kunal Jadhav**

- Portfolio: [kunalcloud.shop](https://kunalcloud.shop/)
- GitHub: [@devkunaljadhav](https://github.com/devkunaljadhav)
- LinkedIn: [Kunal Jadhav](https://www.linkedin.com/in/devkunaljadhav)
- Email: [kunaljadhav1625@gmail.com](mailto:kunaljadhav1625@gmail.com)

---

## License

This project is licensed under the [MIT License](LICENSE).
