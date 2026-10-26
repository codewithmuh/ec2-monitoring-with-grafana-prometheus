# EC2 Monitoring with Prometheus & Grafana

<p align="center">
  <a href="https://github.com/codewithmuh/ec2-monitoring-with-grafana-prometheus/releases"><img src="https://img.shields.io/github/v/release/codewithmuh/ec2-monitoring-with-grafana-prometheus?color=blue&label=version&style=flat-square" alt="GitHub Release"></a>
  <a href="https://github.com/codewithmuh/ec2-monitoring-with-grafana-prometheus/stargazers"><img src="https://img.shields.io/github/stars/codewithmuh/ec2-monitoring-with-grafana-prometheus?style=flat-square" alt="Stars"></a>
  <a href="https://github.com/codewithmuh/ec2-monitoring-with-grafana-prometheus/network/members"><img src="https://img.shields.io/github/forks/codewithmuh/ec2-monitoring-with-grafana-prometheus?style=flat-square" alt="Forks"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green.svg?style=flat-square" alt="License: MIT"></a>
  <a href="https://youtube.com/@codewithmuh"><img src="https://img.shields.io/badge/YouTube-%40codewithmuh-FF0000?style=flat-square&logo=youtube&logoColor=white" alt="YouTube"></a>
  <br>
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus">
  <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Grafana">
  <img src="https://img.shields.io/badge/AWS-EC2-FF9900?style=flat-square&logo=amazon-aws&logoColor=white" alt="AWS EC2">
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker Compose">
</p>

Monitor your EC2 server (or any Linux server) using Prometheus and Grafana, all deployed via Docker Compose.

```mermaid
flowchart LR
    Host["AWS EC2 Host<br/>(CPU / Memory / Disk / Network)"] --> Exporter["Node Exporter<br/><code>:9100/metrics</code>"]
    Exporter -->|Scrape every 15s| Prom["Prometheus Container<br/><code>:9090</code> (Time-Series DB)"]
    Prom --> Grafana["Grafana Container<br/><code>:3000</code> (Dashboards & Visuals)"]
    Grafana --> Engineer["DevOps Engineer<br/>(Real-Time Analytics & Alerts)"]
```

![Github Actions (2)](https://github.com/user-attachments/assets/21f778a9-2216-4537-9792-2f873584aa8e)

---

## 🚀 Tech Stack

- **Prometheus** – Scrapes metrics from Node Exporter
- **Grafana** – Visualizes metrics on dashboards
- **Node Exporter** – Exposes system metrics on EC2
- **Docker Compose** – Manages Prometheus & Grafana stack

---

---

## 📁 Folder Structure

```
.
├── build-process/docker-compose.yml                # Stack definition
├── monitoring/prometheus.yml                    # Prometheus config file
└── README.md
```

---

## ⚙️ Setup Instructions

### 1. 🚀 Launch Node Exporter on EC2
SSH into the EC2 server and run:

#### Necessary Packages Installation on AWS EC2
Install these Packages

```
# Updates the package index to ensure you have the latest information about #available packages.
sudo apt-get update -y

# Installs the Nginx web server with a confirmation flag (-y) to bypass the prompt.
sudo apt install nginx -y

# Installs Docker from the default Ubuntu package repository.
sudo apt install docker.io -y

# Adds the 'ubuntu' user to the 'docker' group, allowing the user to run Docker #commands without sudo.
sudo usermod -aG docker ubuntu

# Activates the changes made to the user group without requiring a system reboot.
newgrp docker

# Sets read, write, and execute permissions for all users on the Docker socket file 
sudo chmod 777 /var/run/docker.sock

# Downloads the latest version of Docker Compose and saves it to #/usr/local/bin/docker-compose.

sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose


# Makes the Docker Compose binary executable.
sudo chmod +x /usr/local/bin/docker-compose

# Verifies the installation of Docker Compose by displaying its version.
docker-compose --version 

```



---

### 2. 📦 Deploy Monitoring Stack

```bash
git clone https://github.com/codewithmuh/ec2-monitoring-with-grafana-prometheus.git
cd ec2-monitoring-with-grafana-prometheus
sudo docker-compose -f "./build-process/docker-compose.yml" up -d --build
```

---


### 4. 📊 Access Grafana

- URL: `http://YOUR_SERVER_IP:3000`
- Default login: `admin / admin`
- Import Dashboard ID: `1860` (Node Exporter Full)

---


## 📬 Contributing

Pull requests are welcome. For major changes, open an issue first to discuss what you would like to change.

---

## 📝 License

[MIT](LICENSE)

---
