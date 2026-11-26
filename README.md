# AI-Powered Infrastructure Monitoring and Auto-Remediation

An end-to-end AIOps platform that combines AWS EC2 monitoring, Prometheus, Alertmanager, Grafana, a Flask-based incident engine, Retrieval-Augmented Generation (RAG), and AI-assisted analysis to detect, investigate, remediate, verify, and report infrastructure incidents.

<p>
  <img src="architecture.png" alt="AIOps platform architecture" width="100%">
</p>

## Overview

The platform continuously collects host and application metrics from Linux servers. Prometheus evaluates alert rules and sends notifications to Alertmanager. Alertmanager posts incidents to a Flask AIOps service, which:

1. Queries Prometheus for live metrics.
2. Identifies the affected EC2 instance.
3. Collects evidence over SSH.
4. Retrieves relevant runbooks from ChromaDB.
5. Uses an OpenAI-compatible model for incident analysis.
6. Optionally performs a guarded remediation action.
7. Verifies the system state.
8. Publishes a concise incident report to Slack.

The repository demonstrates observability, incident response, SRE practices, RAG, and human-supervised infrastructure automation.

## Key Features

- AWS EC2 tag-based service discovery
- Node Exporter infrastructure metrics
- Prometheus alert rules and alert lifecycle management
- Grafana dashboards and visualization
- Alertmanager webhook and Slack integration
- Flask webhook service for incident processing
- SSH evidence collection for CPU, memory, disk, services, and logs
- ChromaDB retrieval from operational runbooks
- OpenAI-compatible root-cause and impact analysis
- Guarded Nginx, CPU, memory, disk, and service remediation
- Post-remediation verification
- Structured Slack incident reports
- systemd services for background execution

## Architecture

```text
EC2 Linux Servers
        |
        +-- Node Exporter (:9100)
        +-- Nginx and Nginx Exporter (:9113)
        |
        v
Prometheus (:9090) --> Alert Rules
        |
        v
Alertmanager (:9093)
        |
        v
Flask AIOps Engine (:5000)
        |
        +-- Prometheus API
        +-- SSH / Paramiko evidence collection
        +-- ChromaDB runbook retrieval
        +-- OpenAI-compatible analysis
        +-- Guarded remediation
        |
        v
Slack Incoming Webhook
```

## Technology Stack

| Layer | Technology |
| --- | --- |
| Cloud infrastructure | AWS EC2, EC2 tags and IAM |
| Operating systems | Amazon Linux 2023 |
| Metrics | Prometheus, Node Exporter |
| Application metrics | Nginx, Nginx Prometheus Exporter |
| Visualization | Grafana |
| Alerting | Alertmanager |
| AIOps API | Python, Flask, Gunicorn |
| Remote evidence | SSH, Paramiko |
| AI analysis | OpenAI-compatible Chat Completions API |
| RAG | ChromaDB, text embeddings |
| Notifications | Slack Incoming Webhooks |
| Service management | systemd, systemctl |

## Repository Contents

| File or directory | Purpose |
| --- | --- |
| `Implementation.txt` | Complete AWS, Prometheus, Grafana, AIOps, RAG, remediation, verification, and troubleshooting guide |
| `allinoneinstallation.sh` | Installs and configures the monitoring server stack on Amazon Linux |
| `node-exporter.sh.txt` | Installs Node Exporter on a monitored Amazon Linux EC2 instance |
| `architecture.png` | Architecture diagram |
| `Screenshoots/` | Deployment and validation screenshots |

## Prerequisites

- An AWS account with permission to create and manage EC2 instances
- Amazon Linux 2023 EC2 instances
- One monitoring server
- One or more target servers
- An IAM role or AWS credentials that allow EC2 discovery
- An inbound-security-rule strategy limited to required source networks
- Slack workspace permission to create an Incoming Webhook
- An API key for an OpenAI-compatible AI service
- An SSH keypair for remote evidence collection

> Never commit API keys, Slack webhook URLs, private keys, or credentials to this repository.

## Deployment Summary

1. Launch the monitoring server and target EC2 instances.
2. Tag target instances with `monitor=node_server`.
3. Export the Slack webhook on the monitoring server:

   ```bash
   export SLACK_WEBHOOK_URL="https://hooks.slack.com/services/REPLACE_ME"
   ```

4. Run the monitoring installer:

   ```bash
   chmod +x allinoneinstallation.sh
   ./allinoneinstallation.sh
   ```

5. Install Node Exporter on each target:

   ```bash
   chmod +x node-exporter.sh.txt
   sudo ./node-exporter.sh.txt
   ```

6. Add Prometheus as the Grafana data source at `http://localhost:9090`.
7. Deploy the Flask AIOps service, SSH inventory, environment file, RAG knowledge base, and systemd unit described in `Implementation.txt`.
8. Configure Alertmanager to send alerts to `http://localhost:5000/alert`.
9. Generate a controlled test alert or stop a test service.
10. Verify the alert in Prometheus, Alertmanager, Grafana, the AIOps logs, and Slack.

## Default Access

| Service | URL |
| --- | --- |
| Prometheus | `http://<monitoring-server-ip>:9090` |
| Alertmanager | `http://<monitoring-server-ip>:9093` |
| Grafana | `http://<monitoring-server-ip>:3000` |
| AIOps health endpoint | `http://<monitoring-server-ip>:5000/` |

The Grafana setup page uses `admin/admin` initially. Change the password immediately after the first login.

## Monitoring and Alert Examples

The baseline rules include:

- `InstanceDown`: a monitored target is unavailable
- `HighCPUUsage`: sustained CPU utilization is above the configured threshold
- `HighMemoryUsage`: sustained memory utilization is above the configured threshold
- `HighDiskUsage`: filesystem utilization is above the configured threshold
- `NginxDown`: Nginx is not reported by the Nginx Exporter

Recommended warning thresholds should match the workload. The included learning configuration deliberately uses low thresholds for demonstrations; production thresholds should be tuned using historical utilization and SLO requirements.

## Auto-Remediation Safety

Auto-remediation is disabled unless explicitly enabled with an environment variable:

```bash
AUTO_REMEDIATE=true
```

Example actions in the implementation include:

- Restarting an explicitly identified service
- Collecting the highest CPU or memory consumers
- Clearing the operating-system page cache
- Cleaning old journal and temporary files
- Testing the Nginx configuration before starting Nginx
- Verifying service and exporter state after remediation

Before production use:

- Run remediation in review or approval mode first
- Restrict SSH and sudo privileges
- Add allowlists for services and hosts
- Add retry limits, cooldown periods, and rate limits
- Verify rollbacks and maintenance windows
- Log every action and command result
- Avoid clearing caches or restarting services for ambiguous alerts

## Screenshot Gallery

| Environment | Screenshot |
| --- | --- |
| AWS EC2 instances | ![EC2 instances](Screenshoots/ec2-instances.png) |
| Prometheus targets | ![Prometheus](Screenshoots/prometheus.png) |
| Prometheus alerts | ![Prometheus alerts](Screenshoots/prometheus-alerts.png) |
| Grafana dashboard | ![Grafana](Screenshoots/grafana.png) |
| Grafana logs | ![Grafana logs](Screenshoots/grafana-logs.png) |
| Monitoring server logs | ![Monitoring logs](Screenshoots/monetring-server-logs.png) |
| Slack channel | ![Slack channel](Screenshoots/slack-channel.png) |
| Slack alerts | ![Slack alerts](Screenshoots/slack-aleart-output.png) |
| Slack webhook setup | ![Slack webhook setup](Screenshoots/slack-api-webhooks.png) |

## Validation Checklist

- All target EC2 instances appear as `UP` in Prometheus
- CPU, memory, disk, and network metrics are populated
- Alert rules pass `promtool check config` and `promtool check rules`
- Alertmanager configuration passes `amtool check-config`
- Grafana can query Prometheus
- The Flask health endpoint returns `status: running`
- Alertmanager successfully calls the AIOps webhook
- SSH inventory entries resolve to the correct users and addresses
- RAG runbook ingestion completes successfully
- Slack receives the incident report
- Post-remediation metrics show recovery
- The AIOps service remains active in systemd

## Security Considerations

- Use AWS IAM roles instead of embedding cloud credentials
- Restrict security groups to approved management addresses
- Store API keys and webhooks in environment files or a secrets manager
- Set `EnvironmentFile` permissions appropriately, for example `chmod 600 /opt/aiops/.env`
- Use a dedicated SSH key with least-privilege sudo rules
- Rotate credentials immediately if any secret is exposed
- Use HTTPS for public-facing integrations
- Validate incoming Alertmanager payloads
- Keep remediation actions explicit and auditable

## Troubleshooting

```bash
# Validate Prometheus configuration
sudo promtool check config /etc/prometheus/prometheus.yml
sudo promtool check rules /etc/prometheus/alert.rules.yml

# Validate Alertmanager configuration
sudo amtool check-config /etc/alertmanager/alertmanager.yml

# Check service status
sudo systemctl status prometheus alertmanager grafana-server aiops

# Follow AIOps and Alertmanager logs
sudo journalctl -u aiops -f
sudo journalctl -u alertmanager -f

# Verify Alertmanager API alerts
curl http://localhost:9093/api/v2/alerts
```

## Resume Highlights

- Designed and deployed an AWS EC2 observability platform with Prometheus EC2 discovery, Node Exporter, Grafana, and Alertmanager.
- Built a Flask webhook and incident-processing engine for live metric retrieval and SSH evidence collection.
- Implemented ChromaDB-based RAG to ground AI incident analysis in operational runbooks.
- Added controlled auto-remediation with configuration validation and post-remediation verification.
- Delivered structured AIOps incident reports to Slack, reducing manual detection and recovery effort.
- Applied SRE concepts including alert lifecycles, RCA, recovery verification, MTTR reduction, and preventive measures.

## Cleanup

Before ending the lab:

1. Disable and stop auto-remediation.
2. Rotate or revoke the AI API key.
3. Rotate or remove Slack webhooks.
4. Remove generated SSH keys and credentials.
5. Back up useful logs or dashboards.
6. Terminate AWS EC2 instances and remove unused security groups, volumes, and IAM resources.

## License

Add your preferred license before publishing or distributing this project.
