# 🖥️ Complete Monitoring Setup Guide
## Prometheus + Grafana + Alertmanager → Microsoft Teams Alerts on Ubuntu VPS (Docker)

> **Who is this for?** Someone setting this up for the first time. Every single step is explained. Nothing is skipped.

---

## 📋 Table of Contents

1. [What We Are Building](#what-we-are-building)
2. [Prerequisites - What You Need Before Starting](#prerequisites)
3. [STEP 1 - SSH Into Your VPS](#step-1--ssh-into-your-vps)
4. [STEP 2 - Install Docker on Ubuntu](#step-2--install-docker-on-ubuntu)
5. [STEP 3 - Create the Microsoft Teams Webhook URL](#step-3--create-the-microsoft-teams-webhook-url)
6. [STEP 4 - Create the Folder Structure](#step-4--create-the-folder-structure)
7. [STEP 5 - Write All the Config Files](#step-5--write-all-the-config-files)
8. [STEP 6 - Start Everything with Docker Compose](#step-6--start-everything-with-docker-compose)
9. [STEP 7 - Set Up Grafana Dashboard](#step-7--set-up-grafana-dashboard)
10. [STEP 8 - Test Your Alert](#step-8--test-your-alert)
11. [STEP 9 - Secure Grafana with Nginx + HTTPS](#step-9--secure-grafana-with-nginx--https)
12. [Troubleshooting](#troubleshooting)

---

## What We Are Building

Here is the exact flow of what happens when your server CPU or RAM goes above 70%:

```
Your VPS
  └── Node Exporter        → collects CPU, RAM metrics every 15 seconds
  └── Prometheus           → stores metrics, checks "is CPU > 70%?"
  └── Alertmanager         → receives the fired alert, routes it
  └── prometheus-msteams   → translates alert to Teams format
  └── Microsoft Teams      → posts the alert message to your channel
  └── Grafana              → visual dashboard for you to watch in real-time
```

---

## Prerequisites

Before you start, make sure you have:

- [ ] A **Ubuntu 20.04 or 22.04** VPS (any cloud provider: DigitalOcean, Hetzner, Linode, AWS EC2, etc.)
- [ ] You know your **VPS IP address** (example: `192.168.1.100`)
- [ ] **SSH access** to your VPS (either via password or SSH key)
- [ ] A **Microsoft Teams account** with permission to add Workflows in at least one channel
- [ ] A domain name pointing to your VPS (optional, only needed for HTTPS in Step 9)

> **⚠️ Important:** You do NOT need to install anything on your local Windows machine. Everything happens ON the VPS.

---

## STEP 1 - SSH Into Your VPS

**What is SSH?** It lets you control your VPS remotely through a terminal.

### On Windows:
Open **PowerShell** or **Windows Terminal** and type:

```bash
ssh your_username@YOUR_VPS_IP
```

**Example:**
```bash
ssh root@192.168.1.100
```

- It will ask: `Are you sure you want to continue connecting? (yes/no)` → type `yes` and press Enter
- Then type your VPS password and press Enter (you won't see the password as you type - that's normal)

✅ **You are in when you see something like:** `root@your-server-name:~#`

---

## STEP 2 - Install Docker on Ubuntu

We will install Docker the **official way** (not the outdated version from Ubuntu's default package list).

### 2.1 - Remove any old Docker versions (just in case)

Copy and paste this entire block as one command:

```bash
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt remove $pkg -y; done
```

> It is okay if it says "Package not found" - that just means you have a clean system.

### 2.2 - Install required tools

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg
```

### 2.3 - Add Docker's official GPG security key

```bash
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

### 2.4 - Add Docker's official repository

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

### 2.5 - Install Docker Engine

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### 2.6 - Verify Docker is working

```bash
sudo docker run hello-world
```

✅ **You should see:** `Hello from Docker! This message shows that your installation appears to be working correctly.`

### 2.7 - Allow running Docker without `sudo` every time

```bash
sudo usermod -aG docker $USER
```

Then **log out and log back in** for this to take effect:

```bash
exit
```

Then SSH back in again:

```bash
ssh your_username@YOUR_VPS_IP
```

### 2.8 - Verify Docker Compose is available

```bash
docker compose version
```

✅ **You should see something like:** `Docker Compose version v2.x.x`

---

## STEP 3 - Create the Microsoft Teams Webhook URL

> **⚠️ IMPORTANT:** Microsoft retired the old "Incoming Webhook Connector" in 2024. You MUST use the new **Workflows** method described below.

### 3.1 - Create a Team for alerts (if you don't have one)

1. In Teams left sidebar, click **"Teams"**
2. Click **"Join or create a team"** → **"Create team"**
3. Choose **"From scratch"**
4. Select **"Private"** ← (choose Private - this is only for your DevOps team, not the whole org)
5. Name it `Server Alerts`
6. The first channel name will auto-fill as `Server Alerts` - leave it
7. Click **"Create"**
8. Add your team members (or skip for now)

### 3.2 - Open the Workflows panel

1. In the left sidebar, click the **Workflows icon** (looks like a swirly arrow icon) - OR
2. Alternatively, click the **three dots (...)** next to your "Server Alerts" channel name → click **"Workflows"**

### 3.3 - Search for the webhook template

1. In the Workflows search box, type: `webhook`
2. You will see these options appear:
   - Send webhook alerts from specific people to a channel
   - Send webhook alerts from people in an org to a channel
   - Send webhook alerts to a chat
   - **Send webhook alerts to a channel** ← Click this one

### 3.4 - Configure the workflow

You will see a screen titled **"Send webhook alerts to channel"** with two dropdowns:

1. **"Team the channel is in"** → click the dropdown → select **"Server Alerts"**
2. **"Channel"** → click the dropdown → select **"Server Alerts"**
3. Click **"Save"**

### 3.5 - Copy your Webhook URL

After clicking Save, Teams will show you a screen with your **Webhook URL**.

It will look something like:
```
https://prod-XX.westus.logic.azure.com:443/workflows/abc123.../triggers/manual/paths/invoke?api-version=...
```

**COPY THIS URL RIGHT NOW.** Paste it in Notepad and keep it safe. You will use it in Step 5.

> **⚠️ Treat this URL like a password.** Anyone with this URL can post messages to your Teams channel. Never share it publicly or commit it to GitHub.

---

### 3.6 - Enable Popup Notifications for Everyone (the @everyone equivalent)

> **Why?** By default Teams only notifies you if someone @mentions you. But since alerts are posted by a bot/webhook, nobody gets a popup unless you configure this. Every team member needs to do this once.

**Each person on your team needs to do this:**

1. Right-click on the **Server Alerts** channel name in the left sidebar (or click the three dots `...` next to it)
2. Click **"Channel notifications"**
3. A popup appears titled **"Channel notification settings"**
4. Under **"Notify me for all new posts"** - click the dropdown (it will say "Off" by default)
5. Select **"Show in Activity and banner"**
6. Click **"Save"**

> **What does "Show in Activity and banner" mean?**
> - **Banner** = popup notification appears on screen even when Teams is minimized
> - **Activity** = also shows in your Teams notification bell

- Every team member who does this will get a popup banner on their screen the moment any alert fires in this channel - no @mention needed.

---

## STEP 4 - Create the Folder Structure

Back in your VPS terminal, let's create a clean folder structure to keep all config files organized.

```bash
mkdir -p ~/monitoring/prometheus/rules
mkdir -p ~/monitoring/alertmanager
mkdir -p ~/monitoring/grafana/provisioning/datasources
mkdir -p ~/monitoring/grafana/provisioning/dashboards
```

Go into the monitoring folder:

```bash
cd ~/monitoring
```

Check that all folders were created:

```bash
ls -la
```

✅ You should see: `prometheus  alertmanager  grafana`

---

## STEP 5 - Write All the Config Files

We will create 6 files. Do them one by one exactly as shown.

---

### 📄 File 1: `docker-compose.yml`

This is the master file that tells Docker what services to run.

```bash
nano docker-compose.yml
```

> **What is nano?** It is a simple text editor inside the terminal. You type your content, then save it.

Paste the following content exactly:

```yaml
version: '3.8'

volumes:
  prometheus_data: {}
  grafana_data: {}

networks:
  monitoring:
    driver: bridge

services:

  # ── Collects server metrics (CPU, RAM, Disk, Network) ──
  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    restart: unless-stopped
    pid: host
    volumes:
      - /:/host:ro,rslave
    command:
      - '--path.rootfs=/host'
    networks:
      - monitoring

  # ── Stores metrics and evaluates alert rules ──
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    restart: unless-stopped
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
      - ./prometheus/rules:/etc/prometheus/rules
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.enable-lifecycle'
    ports:
      - "127.0.0.1:9090:9090"
    networks:
      - monitoring

  # ── Receives alerts from Prometheus and routes them ──
  alertmanager:
    image: prom/alertmanager:latest
    container_name: alertmanager
    restart: unless-stopped
    volumes:
      - ./alertmanager/alertmanager.yml:/etc/alertmanager/alertmanager.yml
    command:
      - '--config.file=/etc/alertmanager/alertmanager.yml'
    ports:
      - "127.0.0.1:9093:9093"
    networks:
      - monitoring

  # ── Translates Alertmanager alerts to Microsoft Teams format ──
  prometheus-msteams:
    image: quay.io/prometheusmsteams/prometheus-msteams:latest
    container_name: promteams
    restart: unless-stopped
    environment:
      - TEAMS_INCOMING_WEBHOOK_URL=PASTE_YOUR_TEAMS_WEBHOOK_URL_HERE
      - TEAMS_REQUEST_URI=alertmanager
    ports:
      - "127.0.0.1:2000:2000"
    networks:
      - monitoring

  # ── Visual dashboard to monitor metrics in real-time ──
  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    restart: unless-stopped
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=YourStrongPasswordHere
      - GF_USERS_ALLOW_SIGN_UP=false
    ports:
      - "6996:3000"
    networks:
      - monitoring
```

> **IMPORTANT - Two things to change before saving:**
> 1. Replace `PASTE_YOUR_TEAMS_WEBHOOK_URL_HERE` with the URL you copied in Step 3.5
> 2. Replace `YourStrongPasswordHere` with a strong password you will use to log into Grafana

**To save in nano:**
- Press `Ctrl + X`
- Press `Y` (yes, save)
- Press `Enter` (keep the filename)

---

### 📄 File 2: `prometheus/prometheus.yml`

This tells Prometheus what to monitor and where alert rules are.

```bash
nano prometheus/prometheus.yml
```

Paste:

```yaml
global:
  scrape_interval: 15s        # Pull metrics every 15 seconds
  evaluation_interval: 15s    # Check alert rules every 15 seconds

# Tell Prometheus to send fired alerts to Alertmanager
alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - alertmanager:9093

# Load alert rule files
rule_files:
  - "rules/*.yml"

# What to scrape (collect metrics from)
scrape_configs:

  # Monitor Prometheus itself
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  # Monitor THIS server (CPU, RAM, Disk, etc.)
  # ⚠️ Replace YOUR_MAIN_SERVER_IP with your actual VPS IP e.g. 4.240.117.31
  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter:9100']
        labels:
          instance: 'main-server (YOUR_MAIN_SERVER_IP)'

  # ── MULTIPLE SERVERS - add extra servers here ──
  # For each extra server (DB server, web server, etc.):
  #   1. SSH into that server
  #   2. Install Node Exporter on it (see "Adding Extra Servers" section at the bottom)
  #   3. Add its IP here like below:
  #
  # - job_name: 'db-server'
  #   static_configs:
  #     - targets: ['DB_SERVER_IP:9100']
  #       labels:
  #         instance: 'db-server (DB_SERVER_IP)'
  #
  # - job_name: 'web-server-2'
  #   static_configs:
  #     - targets: ['WEB_SERVER_2_IP:9100']
  #       labels:
  #         instance: 'web-server-2 (WEB_SERVER_2_IP)'
```

> **⚠️ Important:** Replace `YOUR_MAIN_SERVER_IP` with your actual VPS IP address. This makes your Teams alerts show a human-readable server name + IP instead of `node-exporter:9100`.

Save: `Ctrl + X` → `Y` → `Enter`

---

### 📄 File 3: `prometheus/rules/alerts.yml`

This is where we define the actual "if CPU > 70%, fire an alert" rule.

```bash
nano prometheus/rules/alerts.yml
```

Paste:

```yaml
groups:
  - name: ResourceAlerts
    rules:

      # ── Alert when CPU usage goes above 90% for 1 minute ──
      - alert: HighCPUUsage
        expr: 100 * (1 - avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[1m]))) > 90
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: "⚠️ High CPU Usage on {{ $labels.instance }}"
          description: "CPU usage is {{ humanize $value }}% - above 90% threshold for more than 1 minute."

      # ── Alert when RAM usage goes above 90% for 1 minute ──
      - alert: HighMemoryUsage
        expr: 100 * (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) > 90
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: "⚠️ High Memory Usage on {{ $labels.instance }}"
          description: "Memory usage is {{ humanize $value }}% - above 90% threshold for more than 1 minute."

      # ── Alert when Disk usage goes above 90% for 1 minute ──
      - alert: HighDiskUsage
        expr: 100 * (1 - (node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"})) > 90
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "🔴 High Disk Usage on {{ $labels.instance }}"
          description: "Disk usage is {{ humanize $value }}% - above 90% threshold for more than 1 minute."
```

> **What does `for: 1m` mean?** The condition must be true for 1 continuous minute before the alert fires. Alert fires fast - within 1 minute of crossing 90%.

Save: `Ctrl + X` → `Y` → `Enter`

---

### 📄 File 4: `alertmanager/alertmanager.yml`

This tells Alertmanager where to send the alert (to the prometheus-msteams bridge).

```bash
nano alertmanager/alertmanager.yml
```

Paste:

```yaml
global:
  resolve_timeout: 3m   # How long before a resolved alert is marked "OK"

route:
  group_by: ['alertname', 'instance']
  group_wait: 30s          # Wait 30s before sending the first alert (to group multiple alerts)
  group_interval: 5m       # Wait 5m before sending updates for the same alert group
  repeat_interval: 5m       # Resend the alert every 5 minutes if it's still firing
  receiver: 'teams'

receivers:
  - name: 'teams'
    webhook_configs:
      - url: 'http://promteams:2000/alertmanager'
        send_resolved: true   # Also send a message when the alert is resolved (back to normal)
```

Save: `Ctrl + X` → `Y` → `Enter`

---

### 📄 File 5: `grafana/provisioning/datasources/prometheus.yml`

This automatically connects Grafana to Prometheus when it starts (so you don't have to do it manually in the UI).

```bash
nano grafana/provisioning/datasources/prometheus.yml
```

Paste:

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: true
```

Save: `Ctrl + X` → `Y` → `Enter`

---

### 📄 File 6: `grafana/provisioning/dashboards/dashboard.yml`

This tells Grafana where to find dashboard JSON files (for auto-loading dashboards).

```bash
nano grafana/provisioning/dashboards/dashboard.yml
```

Paste:

```yaml
apiVersion: 1

providers:
  - name: 'default'
    orgId: 1
    folder: ''
    type: file
    disableDeletion: false
    updateIntervalSeconds: 10
    options:
      path: /etc/grafana/provisioning/dashboards
```

Save: `Ctrl + X` → `Y` → `Enter`

---

### ✅ Verify Your File Structure

Run this to make sure all files exist:

```bash
find ~/monitoring -type f
```

You should see:
```
/root/monitoring/docker-compose.yml
/root/monitoring/prometheus/prometheus.yml
/root/monitoring/prometheus/rules/alerts.yml
/root/monitoring/alertmanager/alertmanager.yml
/root/monitoring/grafana/provisioning/datasources/prometheus.yml
/root/monitoring/grafana/provisioning/dashboards/dashboard.yml
```

---

## STEP 6 - Start Everything with Docker Compose

Make sure you are in the monitoring folder:

```bash
cd ~/monitoring
```

Start all services:

```bash
docker compose up -d
```

> The `-d` flag means "detached" - it runs in the background so you can keep using the terminal.

The first time, Docker will **download the images** (this may take 2-5 minutes depending on your internet speed). You will see something like:

```
Pulling node-exporter ... done
Pulling prometheus ... done
Pulling alertmanager ... done
Pulling promteams ... done
Pulling grafana ... done
```

### 6.1 - Check that all containers are running

```bash
docker compose ps
```

✅ **All services should show `Up` or `running` status:**

```
NAME                STATUS
node-exporter       Up
prometheus          Up
alertmanager        Up
promteams           Up
grafana             Up
```

If any service shows `Exited`, check what went wrong:

```bash
docker compose logs <service-name>
```

Example: `docker compose logs prometheus`

### 6.2 - Verify Prometheus is working

```bash
curl http://localhost:9090/-/healthy
```

✅ Should return: `Prometheus Server is Healthy.`

### 6.3 - Verify Alertmanager is working

```bash
curl http://localhost:9093/-/healthy
```

✅ Should return: `OK`

---

## STEP 7 - Set Up Grafana Dashboard

Now let's open Grafana and set up a visual dashboard for your server.

### 7.1 - Open Grafana in your browser

Go to your browser and type:

```
http://YOUR_VPS_IP:6996
```

**Example:** `http://192.168.1.100:6996`

### 7.2 - Log in

- **Username:** `admin`
- **Password:** *(the password you set in docker-compose.yml in Step 5, File 1)*

---

### 7.3 - Add Prometheus as a Data Source (MUST DO THIS FIRST)

> **Why?** Grafana needs to know where Prometheus is running before it can display any data. Without this step, when you try to import a dashboard, the "Prometheus" dropdown will be empty.

1. On the left sidebar, click **"Connections"** (plug icon)
2. Click **"Data sources"**
3. Click the blue **"Add new data source"** button (top right)
4. In the search box, type `Prometheus` and click on it
5. In the **"Prometheus server URL"** field, type exactly:
   ```
   http://prometheus:9090
   ```
   > **Why `prometheus` and not `localhost`?** Because both Grafana and Prometheus are running as Docker containers on the same internal network. Docker containers talk to each other using their container names, not `localhost`.
6. Scroll down and click the blue **"Save & test"** button
7. ✅ You should see a green message: **"Successfully queried the Prometheus API"**

If you see an error, check that Prometheus is running:
```bash
docker compose ps
```

---

### 7.4 - Import the Node Exporter Dashboard

Now that Prometheus is connected, import a pre-built dashboard.

1. On the left sidebar, click the **grid icon** (Dashboards)
2. Click **"New"** → **"Import"**
3. In the **"Import via grafana.com"** field, type: **`1860`** and click **"Load"**
   > Dashboard ID `1860` is the most popular Node Exporter dashboard in the Grafana community. Shows CPU, RAM, Disk, Network in real-time.
4. You will see a screen with **Name**, **Folder**, and **UID** fields
   > **Note:** In newer versions of Grafana, the Prometheus dropdown does NOT appear on the import screen. That is completely normal. Grafana automatically uses your default Prometheus data source.
5. Leave everything as-is and click **"Import"**

✅ The dashboard will load automatically with live data - CPU, RAM, Disk, Network graphs all showing real-time metrics from your server.

> **If panels show "No data":** Go to Connections → Data sources → click "Prometheus" → scroll down → click "Save & test" → make sure it shows green ✅ success.

---

## STEP 8 - Test Your Alert

> **Do this AFTER completing Step 9 (Nginx + HTTPS).** Full testing steps are in **Step 10** below.




## STEP 9 - Secure Grafana with Nginx + HTTPS

> **Why?** Right now Grafana is accessible over plain HTTP. Your password is sent unencrypted. This step puts Nginx in front of it and adds a free SSL certificate (HTTPS).

> **Requirement:** You need a domain name pointing to your VPS IP (e.g., `monitor.yourdomain.com`).

### 9.1 - Install Nginx and Certbot

```bash
sudo apt install -y nginx certbot python3-certbot-nginx
```

### 9.2 - Create Nginx config for Grafana

```bash
sudo nano /etc/nginx/sites-available/grafana
```

Paste (replace `monitor.yourdomain.com` with your actual domain):

```nginx
server {
    listen 80;
    server_name monitor.yourdomain.com;

    location / {
        proxy_pass http://localhost:6996;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Save: `Ctrl + X` → `Y` → `Enter`

### 9.3 - Enable the config

```bash
sudo ln -s /etc/nginx/sites-available/grafana /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### 9.4 - Get a free SSL certificate from Let's Encrypt

```bash
sudo certbot --nginx -d monitor.yourdomain.com
```

- Enter your email when asked
- Agree to terms: type `Y`
- Choose redirect option: type `2` (redirect HTTP to HTTPS)

✅ Now your Grafana is accessible at `https://monitor.yourdomain.com` with full HTTPS encryption.

### 9.5 - Block Grafana's direct port (optional but recommended)

Since Grafana is now behind Nginx, block the direct port:

```bash
sudo ufw enable
sudo ufw allow ssh
sudo ufw allow 80
sudo ufw allow 443
sudo ufw deny 6996
```

---

## STEP 10 - Test Your Alerts

Now that Nginx + HTTPS is set up, let's verify the full alert pipeline works.

---

### 10.1 - Send a test alert

Run this on your VPS:

```bash
curl -X POST http://localhost:9093/api/v2/alerts \
  -H "Content-Type: application/json" \
  -d '[
    {
      "labels": {
        "alertname": "TestAlert",
        "instance": "your-vps",
        "severity": "warning"
      },
      "annotations": {
        "summary": "This is a TEST alert",
        "description": "If you see this in Teams, your alert pipeline is working!"
      },
      "startsAt": "2024-01-01T00:00:00Z",
      "endsAt": "2099-01-01T00:00:00Z"
    }
  ]'
```

✅ You should get a Teams message within 30 seconds.

---

### 10.2 - Resolve/delete that test alert

Once you confirmed it works, stop the alert by resolving it (set `endsAt` in the past):

```bash
curl -X POST http://localhost:9093/api/v2/alerts \
  -H "Content-Type: application/json" \
  -d '[
    {
      "labels": {
        "alertname": "TestAlert",
        "instance": "your-vps",
        "severity": "warning"
      },
      "startsAt": "2024-01-01T00:00:00Z",
      "endsAt": "2024-01-01T00:01:00Z"
    }
  ]'
```

✅ Alertmanager marks it as Resolved and sends a green "Resolved" message to Teams automatically.

---

### 10.3 - Spike CPU to trigger a real automatic alert

This tests that Prometheus actually detects real server load and fires an alert on its own - no manual curl needed.

**Install the stress tool:**
```bash
sudo apt install -y stress
```

**Spike all CPU cores to 100% for 10 minutes:**
```bash
stress --cpu $(nproc) --timeout 600
```

> Watch your Grafana dashboard at the same time - you'll see the CPU graph shoot up to 100%. After **1 minute** of sustained load, Prometheus fires the `HighCPUUsage` alert and you'll get a real Teams notification showing your server name and IP.

---

### 10.4 - Kill the CPU spike

To stop the test early (before the 10-minute timeout), press `Ctrl + C` in the terminal, or run this from another terminal:

```bash
killall stress
```

✅ CPU drops back to normal. Within 1-2 minutes you will automatically get a green **"Resolved"** message in Teams.

---

## Troubleshooting

### "Container keeps restarting / shows Exited"

```bash
docker compose logs <container-name>
```

Look at the last few lines for the error message.

### "No message in Teams after test alert"

1. Check the webhook URL is correct in `docker-compose.yml` (no extra spaces)
2. Check promteams logs: `docker compose logs promteams`
3. Verify Alertmanager can reach promteams: `docker compose logs alertmanager`

### "Grafana shows no data"

1. Go to Grafana → Connections → Data Sources → Prometheus → click "Test"
2. If it fails, make sure Prometheus is running: `docker compose ps`

### "Alert rules not appearing in Prometheus"

Check for YAML syntax errors in your rules file:

```bash
docker compose exec prometheus promtool check rules /etc/prometheus/rules/alerts.yml
```

### "Restart everything after changes"

```bash
cd ~/monitoring
docker compose down
docker compose up -d
```

---

## Quick Reference - Useful Commands

| What you want to do | Command |
|---|---|
| Start all services | `docker compose up -d` |
| Stop all services | `docker compose down` |
| Check status | `docker compose ps` |
| View logs of a service | `docker compose logs <name>` |
| Restart a specific service | `docker compose restart <name>` |
| Reload Prometheus config (no restart) | `curl -X POST http://localhost:9090/-/reload` |
| Reload Alertmanager config (no restart) | `curl -X POST http://localhost:9093/-/reload` |

---

## Summary - What You Now Have

| Service | Accessible At | Purpose |
|---|---|---|
| Grafana | `https://monitor.yourdomain.com` | Visual dashboard |
| Prometheus | `localhost:9090` (private) | Metrics store + alert rules |
| Alertmanager | `localhost:9093` (private) | Alert routing |
| prometheus-msteams | `localhost:2000` (private) | Teams webhook bridge |
| Node Exporter | Internal only | Server metrics collector |

**Alert behaviour:**
- CPU > 90% for **1 minute** → Teams message sent
- RAM > 90% for **1 minute** → Teams message sent
- Disk > 90% for **1 minute** → Teams message sent
- When it recovers → Teams "Resolved" message sent automatically
- Each alert shows which server triggered it (name + IP)

---

## 🖥️ Adding a Secondary Server to Monitoring

> **What this does:** Your main server already monitors itself. This section shows you how to also monitor any other server (web server, DB server, etc.) so alerts from ALL servers go to the same Teams channel.

> **The idea in one line:** You install a tiny tool called Node Exporter on the secondary server. Your main Prometheus then pulls metrics from it every 15 seconds automatically.

---

### The example we will use throughout this section:

| | Details |
|---|---|
| **Main server** (already set up) | `4.240.111.129` |
| **Secondary server** (adding now) | `78.65.32.10` |
| **Secondary server nickname** | `web-server-2` |

Replace `78.65.32.10` and `web-server-2` with your actual IP and nickname everywhere below.

---

### PART A — Do this on the SECONDARY server (`78.65.32.10`)

SSH into your secondary server from your local machine:

```bash
ssh root@78.65.32.10
```

---

#### A.1 — Create a dedicated user for Node Exporter

> **Why?** Running services as root is a security risk. We create a locked-down user just for Node Exporter.

```bash
useradd --no-create-home --shell /bin/false node_exporter
```

No output = success. Move on.

---

#### A.2 — Download Node Exporter

```bash
cd /tmp
wget https://github.com/prometheus/node_exporter/releases/download/v1.8.1/node_exporter-1.8.1.linux-amd64.tar.gz
```

Wait for the download to finish. You will see a progress bar.

---

#### A.3 — Extract and install it

```bash
tar xvf node_exporter-1.8.1.linux-amd64.tar.gz
cp node_exporter-1.8.1.linux-amd64/node_exporter /usr/local/bin/
chown node_exporter:node_exporter /usr/local/bin/node_exporter
```

---

#### A.4 — Create a systemd service so it starts automatically on reboot

```bash
nano /etc/systemd/system/node_exporter.service
```

Paste this exactly:

```ini
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter --web.listen-address=0.0.0.0:9100

[Install]
WantedBy=multi-user.target
```

Save: `Ctrl + X` → `Y` → `Enter`

---

#### A.5 — Start Node Exporter and enable it on boot

```bash
systemctl daemon-reload
systemctl enable node_exporter
systemctl start node_exporter
```

---

#### A.6 — Verify it is running

```bash
systemctl status node_exporter
```

✅ You should see: `Active: active (running)`

Also verify the metrics endpoint is live:

```bash
curl http://localhost:9100/metrics | head -5
```

✅ You should see lines starting with `# HELP` and `# TYPE` — Node Exporter is working.

---

#### A.7 — Open port 9100 in the firewall

> **Why?** Your main server needs to reach port 9100 on this server to pull metrics. We open it ONLY for the main server IP.

```bash
ufw allow from 4.240.111.129 to any port 9100
```

> Replace `4.240.111.129` with your actual main server IP.

Verify:

```bash
ufw status
```

You should see: `9100   ALLOW IN   4.240.111.129`

---

**You are done on the secondary server.** Close this SSH session.

---

### PART B — Do this on the MAIN server (`4.240.111.129`)

SSH back into your main server:

```bash
ssh root@4.240.111.129
```

---

#### B.1 — Test that the main server can reach the secondary server

```bash
curl http://78.65.32.10:9100/metrics | head -5
```

✅ You should see metric lines. If you see "Connection refused" — check Step A.7.

---

#### B.2 — Add the secondary server to Prometheus config

```bash
cd ~/monitoring
nano prometheus/prometheus.yml
```

Scroll to the bottom and add a new block:

```yaml
  - job_name: 'web-server-2'
    static_configs:
      - targets: ['78.65.32.10:9100']
        labels:
          instance: 'web-server-2 (78.65.32.10)'
```

Save: `Ctrl + X` → `Y` → `Enter`

---

#### B.3 — Reload Prometheus (no restart, no downtime)

```bash
curl -X POST http://localhost:9090/-/reload
```

---

#### B.4 — Verify Prometheus is scraping the secondary server

```bash
curl http://localhost:9090/api/v1/targets | grep web-server-2
```

✅ You should see `"health":"up"`. If you see `"health":"down"` — go back and check Step A.7.

---

### What happens now

From this point on Prometheus pulls CPU, RAM, Disk from `78.65.32.10` every 15 seconds automatically. If it spikes, Teams gets:

```
⚠️ High CPU Usage on web-server-2 (78.65.32.10)
CPU usage is 94% - above 70% threshold for more than 1 minute.
```

When it recovers, Teams gets a green "Resolved" automatically.

---

### Adding even more servers

Repeat **Part A** on each new server, then add a new block in `prometheus.yml` on the main server:

```yaml
  - job_name: 'db-server'
    static_configs:
      - targets: ['78.45.63.21:9100']
        labels:
          instance: 'db-server (78.45.63.21)'

  - job_name: 'web-server-3'
    static_configs:
      - targets: ['56.41.20.21:9100']
        labels:
          instance: 'web-server-3 (56.41.20.21)'
```

Reload Prometheus after each addition:

```bash
curl -X POST http://localhost:9090/-/reload
```

✅ All servers monitored. One Teams channel. One webhook URL. Every alert shows exactly which server triggered it.


