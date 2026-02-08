# SOC Home Lab - How to Run

## Prerequisites
1. **Ubuntu 22.04** (VM, WSL2, or bare metal)
2. **16GB+ RAM** recommended
3. **Internet connection** for package downloads

## Step-by-Step Instructions

### Step 1: Copy Project to Ubuntu
Transfer the `soc` folder to your Ubuntu system:
```bash
# Option A: SCP from Windows
scp -r /path/to/soc user@ubuntu-ip:/home/user/

# Option B: Git clone (if you push to GitHub)
git clone https://github.com/yourusername/soc-lab.git
cd soc-lab
```

### Step 2: Install Ansible
```bash
sudo apt update
sudo apt install -y ansible python3-pip
```

### Step 3: Configure Inventory
Edit `inventory.ini` if needed:
```bash
nano inventory.ini
# Change wazuh_manager_ip if not running locally
# Change num_endpoint_containers to desired count
```

### Step 4: Run the Playbook
```bash
cd /path/to/soc
ansible-playbook site.yml
```

This will:
- Install Docker
- Deploy Wazuh Manager
- Configure MITRE ATT&CK rules
- Install Grafana + Wazuh plugin
- Spin up endpoint containers
- Set up automated reporting

### Step 5: Access Dashboards
| Service | URL | Default Credentials |
| :--- | :--- | :--- |
| Wazuh | `https://<ubuntu-ip>` | Check terminal output |
| Grafana | `http://<ubuntu-ip>:3000` | admin / admin |

### Step 6: Verify
- Open Wazuh → Check that agents are connected
- Open Grafana → Add Wazuh data source
- Run: `docker ps` → See endpoint containers

## Troubleshooting
| Issue | Solution |
| :--- | :--- |
| Permission denied | Run with `sudo ansible-playbook site.yml` |
| Wazuh not starting | Check: `sudo systemctl status wazuh-manager` |
| Containers not visible | Check: `docker ps -a` |

## Generate a Report Manually
```bash
python3 /opt/soc-reports/generate_report.py
```
Reports are saved to `/opt/soc-reports/`.
