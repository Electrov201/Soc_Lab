# SOC Home Lab - Ansible Automation

Deploy a complete Security Operations Center (SOC) lab with a single command.

## Features
- **Wazuh Manager**: SIEM & EDR with custom detection rules
- **MITRE ATT&CK Mapping**: 6 custom rules mapped to ATT&CK techniques
- **Grafana**: Visualization dashboards
- **Docker Endpoints**: Simulated Linux endpoints with agents
- **Automated Reporting**: Weekly PDF security reports

## Prerequisites
- Ubuntu 22.04 (Server or Desktop)
- Ansible installed (`sudo apt install ansible`)
- Sudo/root access

## Quick Start
```bash
cd /path/to/soc
ansible-playbook site.yml
```

## Access Dashboards
| Service | URL |
| :--- | :--- |
| Wazuh | `https://<your-ip>` |
| Grafana | `http://<your-ip>:3000` |

## MITRE ATT&CK Rules Included
| Technique | Description |
| :--- | :--- |
| T1110.001 | SSH Brute Force |
| T1059.004 | Shell Command Execution |
| T1046 | Port Scan Detection |
| T1070.004 | File Deletion (Evidence Removal) |
| T1078 | Login Outside Business Hours |
| T1053.003 | Cron Job Modification |

## Project Structure
```
├── roles/
│   ├── docker/
│   ├── wazuh_manager/
│   ├── mitre_attack/    # Custom ATT&CK rules
│   ├── grafana/
│   ├── endpoint_containers/
│   └── reporting/       # PDF report generator
```

## Reports
Weekly PDF reports are auto-generated and saved to `/opt/soc-reports/`.

## License
MIT
