# SDE Application Setup

This document provides step-by-step instructions to build and run the SDE application on Linux environments using Podman. For Windows users, use WSL2 and install Podman inside the Ubuntu distro.

## Prerequisites

### Ubuntu 22.04 Quick Setup

If you're on Ubuntu 22.04, run the following commands to install required tools: Git, Python/pip, Podman, and podman-compose. Assumes a standard user with sudo privileges.

```bash
# Update packages
sudo apt update && sudo apt upgrade -y

# Install core tools
sudo apt install -y git python-is-python3

# Install Podman
sudo apt install -y podman

# Upgrade pip and install podman-compose (pinned to the version used by this project)
python3 -m pip install --upgrade pip
python3 -m pip install "podman-compose==1.0.6"

# Quick verification
podman --version
podman-compose --version
git --version
python3 --version
```

**Notes:**

- For rootless Podman (recommended), ensure your user has valid subuid/subgid mappings in `/etc/subuid` and `/etc/subgid` (most Ubuntu installs have this by default). If you encounter "cannot create user namespace" or mapping errors, refer to the Podman rootless setup docs: https://docs.podman.io/en/latest/markdown/podman-rootless.html
- On Windows, use WSL2 and run these commands inside the Ubuntu distro.

## Quick Checklist

- [ ] Install prerequisites (Podman, podman-compose, etc.)
- [ ] Clone the repository
- [ ] Create shared data directories
- [ ] Mount SMB network drives
- [ ] Pull required base images
- [ ] Build custom images
- [ ] Run the application stack
- [ ] Initialize the database
- [ ] Access the services

## Clone the Repository

```bash
git clone https://gitlab.hitechdigital.com/amit.shinde/sde_new.git
cd sde_new
```

## Create Shared Data Directories

Create any shared data directories used by compose volumes:

```bash
mkdir -p SDE_Data
```

## Pull Required Base Images

Pull the base images used in the docker-compose.yml:

```bash
podman pull docker.io/library/nginx:latest
podman pull docker.io/library/mysql:latest
podman pull docker.io/library/rabbitmq:3-management
```

## Build Custom Images with Podman

The repository includes Dockerfiles in `Backend/` and `Frontend/`. Build the local images:

```bash
# Backend
cd Backend
podman build -t sde_azure_backend_rabbit .

# Frontend
cd ../Frontend
podman build -t sde_azure_frontend_rabbit .
```

## Create External Podman Network

The `docker-compose.yml` uses an **external bridge network** named `sde_network`.\
This network must be created **before running `podman-compose up`**.

```bash
# Create external network
podman network create sde_network
```

Verify the CNI configuration version:

```bash
cat /etc/cni/net.d/sde_network.conflist
```

If the file shows `"cniVersion": "1.0.0"`, update it to:

```bash
"cniVersion": "0.4.0"
```

Edit the file if needed:

```bash
nano /etc/cni/net.d/sde_network.conflist
```

## Run the Application Stack with podman-compose

From the repository root (where `docker-compose.yml` is located):

```bash
# Start in detached mode
podman-compose up -d

# Follow logs
podman-compose logs -f

# Stop and remove containers
podman-compose down

# Stop and remove including volumes (removes MySQL data)
podman-compose down -v
```

**Notes and Tips:**

- Check running containers with:

  ```bash
  podman ps
  ```

## Initialize the Database

After starting the services, initialize the MySQL schema. First, identify the MySQL container name using `podman ps`, then use `podman exec` to run the MySQL client inside the container.

```bash
# Navigate to Database directory
cd Database/

# Run database initialization script
./init_database.sh
```

```bash
# List containers
podman ps

# Example: Run MySQL client inside container (replace <mysql_container> with the ID or name, e.g., mysql-container)
podman exec -it <mysql_container> mysql -uroot -proot
```

Run the following SQL commands inside the MySQL prompt (or save to a file and use `mysql < file.sql`):

```sql
USE sde_app;
```

To activate a user for initial login (replace with actual username):

```sql
UPDATE users SET status = 'active' WHERE username = 'your_email@example.com';
UPDATE users SET admin = 'YES' WHERE username = 'your_email@example.com';
```

## Accessing Services

Once the stack is running, access the services as follows:

- **Web Application:** [http://localhost:8080](http://localhost:8080) (via Nginx reverse proxy)
- **Frontend (direct):** [http://localhost:8000](http://localhost:8000)
- **RabbitMQ Management UI:** [http://localhost:15672](http://localhost:15672) (username: guest, password: guest)
- **MySQL:** localhost:3307 (root/root)

## (Optional) Mounting SMB (CIFS) Network Drives on Ubuntu

If the application requires access to SMB network shares (as configured in docker-compose.yml volumes), follow these steps to mount them.

### Step 1: Install Required Package

```bash
sudo apt update
sudo apt install cifs-utils -y
```

### Step 2: Create Mount Point Directory

```bash
sudo mkdir -p /home/$(whoami)/sfa_mounts/Jatin
```

This creates a folder in your home directory where the remote SMB share will be mounted.

### Step 3: Create Credentials File

```bash
sudo mkdir -p /home/$(whoami)/.smb_credentials
sudo nano /home/$(whoami)/.smb_credentials/sfa_share
```

Add the following content (replace with your actual credentials):

```
username=your_smb_username
password=your_smb_password
domain=optional_domain_name   # only if required
```

Set secure permissions:

```bash
sudo chmod 600 /home/$(whoami)/.smb_credentials/sfa_share
```

### Step 4: Configure Auto-Mount in /etc/fstab

Edit the fstab file:

```bash
sudo nano /etc/fstab
```

Add the following line at the end (adjust paths and IPs as needed):

```
# SMB share mount for Jatin
//192.168.10.25/Jatin  /home/$(whoami)/sfa_mounts/Jatin  cifs  credentials=/home/$(whoami)/.smb_credentials/sfa_share,uid=$(id -u),gid=$(id -g),file_mode=0777,dir_mode=0777,vers=3.1.1,cache=loose,actimeo=30,rsize=1048576,wsize=1048576,soft,nounix,serverino  0  0
```

**Note:** Environment variables like `$(whoami)` do not expand in `/etc/fstab`. To dynamically insert expanded paths and user IDs, run:

```bash
echo "//192.168.10.25/Jatin /home/$(whoami)/sfa_mounts/Jatin cifs credentials=/home/$(whoami)/.smb_credentials/sfa_share,uid=$(id -u),gid=$(id -g),file_mode=0777,dir_mode=0777,vers=3.1.1,cache=loose,actimeo=30,rsize=1048576,wsize=1048576,soft,nounix,serverino 0 0" | sudo tee -a /etc/fstab
```

### Step 5: Mount the Share

```bash
sudo mount -a
```

The share will be mounted at `/home/$(whoami)/sfa_mounts/Jatin`.

### Directory Structure Overview

| Path | Description |
|------|-------------|
| `/home/$(whoami)/sfa_mounts/Jatin` | Local directory where the SMB share is mounted |
| `/home/$(whoami)/.smb_credentials/sfa_share` | File storing SMB login credentials |

### Parameter Explanations

| Option | Description |
|--------|-------------|
| `//192.168.10.25/Jatin` | Remote SMB share path (`\\192.168.10.25\Jatin` on Windows) |
| `/home/$(whoami)/sfa_mounts/Jatin` | Local mount point directory |
| `cifs` | Filesystem type for SMB (Common Internet File System) |
| `credentials=...` | Path to credentials file containing SMB username and password |
| `uid=$(id -u)` / `gid=$(id -g)` | Sets ownership of mounted files to the current user |
| `file_mode=0777` | Permission for files (read/write/execute for all) |
| `dir_mode=0777` | Permission for directories |
| `vers=3.1.1` | SMB protocol version (modern & secure) |
| `cache=loose` | Enables loose caching for faster file access |
| `actimeo=30` | Attribute cache timeout (in seconds) |
| `rsize=1048576` / `wsize=1048576` | Read/write buffer size (1 MB each) |
| `soft` | Gracefully fail if the server becomes unreachable |
| `nounix` | Disable UNIX extensions (useful for Windows SMB servers) |
| `serverino` | Use server-provided inode numbers for consistency |
| `0 0` | Disable dump and fsck checks at boot |

### Additional Tips

- To unmount: `sudo umount /home/$(whoami)/sfa_mounts/Jatin`
- For auto-mount on boot without manual mount, add `noauto,x-systemd.automount` to the options in fstab.

### Example Result

```
/home/$(whoami)/
├── .smb_credentials/
│   └── sfa_share
└── sfa_mounts/
    └── Jatin  →  //192.168.10.25/Jatin (mounted share)
```
