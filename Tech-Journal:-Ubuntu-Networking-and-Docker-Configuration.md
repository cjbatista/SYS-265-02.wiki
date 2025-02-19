Tech Journal: Ubuntu Networking and Docker Configuration

Introduction

This tech journal documents the step-by-step process of configuring networking using Netplan on Ubuntu, adding a sudo user, and exploring essential Docker commands. It also covers troubleshooting challenges encountered during the setup process and their resolutions.

Lab Overview
In this lab, I:
Configured a static IP address on an Ubuntu system using Netplan.
Ensured hostname resolution worked correctly by modifying /etc/hosts.
Restarted networking services to apply changes.
Set up Docker containers for WordPress and MySQL.
Learned essential Docker commands.
Resolved issues related to hostname resolution and service failures.
Networking Configuration with Netplan

Step 1: Editing the Netplan Configuration File

Ubuntu uses Netplan for network configuration. The primary configuration file for my system was located at:
sudo nano /etc/netplan/00-installer-config.yaml
The following configuration was used to assign a static IP address:
# This is the network config written by 'subiquity'
network:
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: no
      addresses:
       - 10.0.5.12/24
      routes:
       - to: default
         via: 10.0.5.2
      nameservers:
       search:
        - "charles.local"
       addresses: [10.0.5.5]
  version: 2

Step 2: Applying the Changes
After modifying the configuration, I applied the settings using:
sudo netplan apply
Step 3: Verifying Network Configuration

To confirm the settings were applied correctly, I used:
ip a show ens160
ip route
nslookup docker01-charles
ping docker01-charles
Hostname Resolution Fixes
Problem:

Initially, docker01-charles was resolving to 127.0.1.1 instead of 10.0.5.12.

Solution:
I modified /etc/hosts to ensure proper hostname resolution:
sudo nano /etc/hosts
Updated the file to:
127.0.0.1 localhost
127.0.1.1 docker01-charles
10.0.5.12 docker01-charles

Then, I cleared the DNS cache and re-tested:

sudo systemctl restart systemd-resolved
ping docker01-charles
Now, docker01-charles correctly resolved to 10.0.5.12.
Adding a Sudo User
To add a new sudo user:

Create a new user:
sudo adduser newuser
Add the user to the sudo group:
sudo usermod -aG sudo newuser
Verify the user has sudo privileges:

su - newuser
sudo whoami

This ensures newuser can execute administrative commands using sudo.
Docker Setup and Commands

Step 1: Installing Docker

sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker

Step 2: Running WordPress and MySQL Containers

I deployed a WordPress instance with MySQL using Docker:
sudo docker network create wordpress_network
sudo docker run -d --name charles_db_1 \
  --network wordpress_network \
  -e MYSQL_ROOT_PASSWORD=rootpass \
  -e MYSQL_DATABASE=wordpress \
  -e MYSQL_USER=wp_user \
  -e MYSQL_PASSWORD=wp_pass \
  mysql:5.7

sudo docker run -d --name charles_wordpress_1 \
  --network wordpress_network \
  -e WORDPRESS_DB_HOST=charles_db_1 \
  -e WORDPRESS_DB_USER=wp_user \
  -e WORDPRESS_DB_PASSWORD=wp_pass \
  -e WORDPRESS_DB_NAME=wordpress \
  -p 80:80 \
  wordpress:latest

Step 3: Checking Running Containers
To verify running containers:
docker ps
To view all containers, including stopped ones:

docker ps -a
Step 4: Restarting Containers and Troubleshooting
If a container stops unexpectedly, restart it:

sudo docker start charles_db_1
sudo docker start charles_wordpress_1

To view logs:
docker logs charles_db_1
Common Docker Commands Used
docker start <container> - Start a stopped container.
docker stop <container> - Stop a running container.
docker logs <container> - View logs of a container.
docker exec -it <container> bash - Access a container’s shell.
docker rm <container> - Remove a stopped container.
docker rmi <image> - Remove an image.
docker network ls - List available Docker networks.
Challenges and Resolutions

Issue 1: MySQL Container Exited Unexpectedly

Cause:
The container was not starting due to incorrect environment variables or permissions.
Resolution:
Checked logs using:
docker logs charles_db_1
Ensured the correct database credentials were passed in the docker run command.
Removed and re-created the container with corrected settings.
Issue 2: WordPress Not Accessible by Hostname
Cause:
The hostname docker01-charles was resolving to 127.0.1.1 instead of 10.0.5.12.
Resolution:

Updated /etc/hosts.
Restarted systemd-resolved.

Ensured proper network configuration using netplan apply.