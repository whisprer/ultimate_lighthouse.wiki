🚀 The Ultimate Deployment GuideThis guide will walk you through deploying the Ultimate Lighthouse on a Linux server, turning a new droplet into a professional, production-ready lighthouse beacon.🔧 PrerequisitesSystem: Ubuntu 20.04+ / Debian 11+CPU: x86_64 with AVX2+ (AVX-512 is preferred for maximum performance).RAM: 2GB minimum, 4GB recommended.Network: Public IP with port 9876 accessible.1. SSH and Initial SetupSecure your server and install the necessary tools.# Log in as root
ssh root@your_droplet_ip

# Create a non-root user and grant sudo privileges
adduser wofl
usermod -aG sudo wofl

# Switch to the new user and configure timezone
ssh woflfren@your_droplet_ip
sudo timedatectl set-timezone America/New_York

# Update the system and install essential tools
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl wget htop ufw unzip fail2ban build-essential
2. Firewall and SSH HardeningConfigure your firewall to be locked down and secure your SSH access.# Allow only SSH and the Lighthouse port (9876)
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw allow 9876/tcp
sudo ufw enable
sudo ufw status verbose

# Hard-lock SSH
sudo nano /etc/ssh/sshd_config
# Change the following lines:
# Port 22
# PermitRootLogin no
# PasswordAuthentication no
# MaxAuthTries 3
# LoginGraceTime 45
# Add: AllowUsers wofl

sudo systemctl restart ssh
3. Performance TuningThese kernel-level tweaks will optimize your server for high-concurrency network operations.sudo nano /etc/sysctl.conf
# Add these lines to the end of the file
net.core.somaxconn = 1024
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_max_syn_backlog = 2048
fs.file-max = 100000
net.ipv4.tcp_fin_timeout = 15
net.ipv4.tcp_tw_reuse = 1
net.ipv4.ip_local_port_range = 1024 65000

# Apply the changes
sudo sysctl -p

# Update ulimit settings for file descriptors
sudo nano /etc/security/limits.conf
# Add these lines to the end of the file
* hard nofile 100000
* soft nofile 100000
4. Build and Deploy the Lighthouse# Clone the repository
git clone [https://github.com/your-username/ultimate_lighthouse_beacon.git](https://github.com/your-username/ultimate_lighthouse_beacon.git)
cd ultimate_lighthouse_beacon

# Build the project
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
cmake --build . --config Release

# The final executable is in ./bin/ultimate_lighthouse_beacon
5. Create a systemd ServiceThis ensures the lighthouse automatically starts on boot and restarts if it crashes.sudo nano /etc/systemd/system/lighthouse-beacon.service

# Paste the following into the file
[Unit]
Description=Ultimate Lighthouse Beacon Service
After=network.target

[Service]
ExecStart=/path/to/ultimate_lighthouse_beacon/build/bin/ultimate_lighthouse_beacon
WorkingDirectory=/path/to/ultimate_lighthouse_beacon/
Restart=always
User=wofl

[Install]
WantedBy=multi-user.target

# Enable and start the service
sudo systemctl enable lighthouse-beacon
sudo systemctl start lighthouse-beacon

# Check the status
sudo systemctl status lighthouse-beacon
Congratulations! You have successfully deployed the Ultimate Lighthouse Beacon System. Your lighthouse is now live, blazing fast, and broadcasting globally!