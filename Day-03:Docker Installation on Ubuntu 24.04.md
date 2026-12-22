# **Complete Docker Course – Day 3**

## **Docker Installation and Configuration on Ubuntu 24.04**

Beginner

Ubuntu 24.04 LTS

Hands-on practical

**Today's objective:** Install Docker Engine from the official Docker APT repository, configure the Docker service, verify the installation and run your first Nginx container.

[Install and set up Docker in Linux server(Ubuntu). | by Supanut Laddayam | Feb, 2026 | Medium](https://images.openai.com/static-rsc-4/nQlXJ5VMz7xrzbaZ9RfSMUpKmLUvPBwR0aQmeilynF3uV8Z-bS6NWEredW80K2qYMqHKUqCbRmWxLAXlnIPH1DdhTXbSwQkSwiwFuQppyjxBIduy1ZA8imWbVe_Umk4trSeldJJNzyLs7ujQyIDY0PW0HyrpaDbo0POIqpgjpb8?purpose=inline)

[astronut1911.medium.com](https://astronut1911.medium.com/install-and-set-up-docker-in-linux-server-ubuntu-7498a89c9794?utm_source=chatgpt.com)

## **1. What are we installing?**

Docker provides several components. We will install the following:

| Component             | Purpose                             |
| --------------------- | ----------------------------------- |
| Docker Engine         | Platform for running containers     |
| Docker CLI            | Execute Docker commands             |
| Docker Daemon         | Background service (`dockerd`)      |
| containerd            | Container lifecycle management      |
| runc                  | Low-level container runtime         |
| Docker Buildx         | Advanced image building             |
| Docker Compose plugin | Manage multi-container applications |

**Important:** We will use Docker's official APT repository rather than Ubuntu's potentially older or differently packaged Docker versions.

## **2. Installation architecture**

[Docker Technology - Atul Sharma](https://images.openai.com/static-rsc-4/b9DydifRl3MtMlUKYmjDN3QAR448scELQFaOhMBZxm15BGaTDtdYiOLUY3fdKfMBL2TJyaqraqnwsKOqC-m-tILmtv60jXwRyvxQ5N_FfJ6n0DPB2luK_xaHnXxKPoXRJytWqQReOAvyqZiIbfnPt5Q9YWyU2Rw6MkgwDqEuTU8?purpose=inline)

[atulsharma.dev](https://www.atulsharma.dev/posts/2021-12-19-The-Docker-Technology/?utm_source=chatgpt.com)

After installation, your Ubuntu server will have this architecture:

```
          Ubuntu 24.04
               |
               v
          Docker CLI
               |
               v
          Docker Daemon
            dockerd
               |
               v
           containerd
               |
               v
             runc
               |
               v
       Docker Containers
```

## **3. Step 1 – Update Ubuntu packages**

Open your Ubuntu terminal.

Execute:

```
sudo apt update
```

**Explanation:**

- `sudo` – Execute with administrator privileges.
- `apt` – Ubuntu package management tool.
- `update` – Refresh package repository information.

Next:

```
sudo apt upgrade -y
```

This updates installed packages where applicable.

Check your Ubuntu version:

```
lsb_release -a
```

Expected:

```
Distributor ID: Ubuntu
Description:    Ubuntu 24.04 LTS
```

## **4. Step 2 – Remove conflicting Docker packages**

Before installing Docker Engine, remove packages that could conflict with the official Docker packages.

Execute:

```
sudo apt remove -y docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc
```

**Important:** This command removes conflicting packages if present. It does not remove your personal project files.

If this is a fresh Ubuntu installation, some packages may not be installed. That is normal.

## **5. Step 3 – Install prerequisite packages**

Execute:

```
sudo apt install -y ca-certificates curl
```

Explanation:

| Package         | Purpose                                                   |
| --------------- | --------------------------------------------------------- |
| ca-certificates | Certificate authority certificates for secure connections |
| curl            | Transfers data from URLs                                  |

Check curl:

```
curl --version
```

Check certificates package:

```
dpkg -l ca-certificates
```

## **6. Step 4 – Add Docker official GPG key**

Docker uses a GPG key to verify the authenticity of packages from its repository.

Create the key directory:

```
sudo install -m 0755 -d /etc/apt/keyrings
```

Download Docker's GPG key:

```
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
-o /etc/apt/keyrings/docker.asc
```

Give APT permission to read the key:

```
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Verify the key file:

```
ls -l /etc/apt/keyrings/docker.asc
```

You should see the `docker.asc` file.

**What does GPG do?**

GPG helps verify that software packages come from a trusted source and have not been modified unexpectedly.

## **7. Step 5 – Add Docker APT repository**

Now configure the official Docker package repository.

Execute this complete command:

```
sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

Let's understand the configuration:

| Parameter     | Meaning                         |
| ------------- | ------------------------------- |
| Types         | Package repository type         |
| URIs          | Docker repository URL           |
| Suites        | Ubuntu release codename         |
| Components    | Stable package channel          |
| Architectures | System CPU architecture         |
| Signed-By     | GPG key used to verify packages |

For Ubuntu 24.04, the release codename is:

```
noble
```

Check the configured repository:

```
cat /etc/apt/sources.list.d/docker.sources
```

## **8. Step 6 – Update package information**

Execute:

```
sudo apt update
```

This time Ubuntu also retrieves package information from the Docker repository.

Check available Docker packages:

```
apt-cache policy docker-ce
```

You should see available versions from Docker's official repository.

## **9. Step 7 – Install Docker Engine**

Now install Docker and its related components.

Execute:

```
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### **Explanation of each package**

**1. docker-ce**

Docker Community Edition Engine.

**2. docker-ce-cli**

Docker command-line interface.

**3. containerd.io**

Container runtime component.

**4. docker-buildx-plugin**

Advanced Docker image building functionality.

**5. docker-compose-plugin**

Allows you to use Docker Compose commands.

Installation command

Wait until installation completes.

## **10. Step 8 – Start Docker service**

Start Docker:

```
sudo systemctl start docker
```

Check service status:

```
sudo systemctl status docker
```

Expected output:

```
Active: active (running)
```

[How to install and use Docker on Ubuntu 24.04 — Destination Earth Data Lake 0.0.1 documentation](https://images.openai.com/static-rsc-4/I8ar-yJpiGBuAtkFfFzorH7opDmSN6JtZd3BNUrZJ2g-i-lAh50vpUeTq0zZsmjcpS5oQ790dY7uercQzw0CiLs5B9f3uuZcS31kuJwn4MIHD0bIWDSOpJVethjuFLhpmCmOFWu7le89ThmcJD7xw0KUrRGUGTMYUUa7TlEWB3A?purpose=inline)

[destine-data-lake-docs.data.destination-earth.eu](https://destine-data-lake-docs.data.destination-earth.eu/en/latest/dedl-big-data-processing-services/Islet-service/cloud/How-to-use-Docker-on-Ubuntu/How-to-use-Docker-on-Ubuntu.html?utm_source=chatgpt.com)

Press `q` to exit the status screen.

### **Enable Docker at system startup**

```
sudo systemctl enable docker
```

This ensures Docker starts automatically when Ubuntu boots.

Check:

```
sudo systemctl is-enabled docker
```

Expected:

```
enabled
```

### **Restart Docker service**

```
sudo systemctl restart docker
```

Check again:

```
sudo systemctl is-active docker
```

Expected:

```
active
```

## **11. Step 9 – Verify Docker installation**

Now execute these commands.

**Check Docker version:**

```
docker --version
```

Example output:

```
Docker version 28.x.x, build xxxxxxx
```

The exact version depends on the repository version available at installation time.

**Check Docker information:**

```
sudo docker info
```

This displays:

- Server version
- Storage driver
- Operating system
- Number of containers
- Number of images
- CPU information
- Memory information
- Runtime information

**Check Docker client:**

```
docker version
```

You should see both:

```
Client:
 Version: ...

Server:
 Engine:
  Version: ...
```

**Check containerd:**

```
containerd --version
```

**Check Docker Compose:**

```
docker compose version
```

**Check Buildx:**

```
docker buildx version
```

## **12. Step 10 – Run your first Docker container**

Congratulations! Now let's run your first container.

We will use Nginx.

What is Nginx?

Nginx is a web server commonly used to serve websites and act as a reverse proxy.

[Exploring Microsoft Radius Application Platform - The New Stack](https://images.openai.com/static-rsc-4/TVh8NxOjrWasvQG3Ae95i_dL5bEu1nzCiftb6WYyr_LjVr4xiLzAtNVMkOMzC6ltoVuIbgWdRjISZ7WqIkfxo7zjjKHoeRP3LtK6wQOdnmlLpvhqERsg61q_SmMtQ8oMgSVNPldOcUffitxZS8h-BHqaUXWQmQKL24qPYpJdOz0?purpose=inline)

[thenewstack.io](https://thenewstack.io/exploring-microsoft-radius-application-platform/?utm_source=chatgpt.com)

### **Pull Nginx image**

```
sudo docker pull nginx
```

This downloads the Nginx image from Docker Hub.

### **Check downloaded images**

```
sudo docker images
```

Example:

```
REPOSITORY   TAG       IMAGE ID       SIZE
nginx        latest    xxxxxxxx       ...
```

### **Run Nginx container**

```
sudo docker run -d --name my-nginx -p 8080:80 nginx
```

Let's understand this command.

| Parameter    | Explanation                         |
| ------------ | ----------------------------------- |
| `docker run` | Create and start container          |
| `-d`         | Run in background                   |
| `--name`     | Assign container name               |
| `my-nginx`   | Container name                      |
| `-p`         | Publish port                        |
| `8080:80`    | Host port 8080 to container port 80 |
| `nginx`      | Docker image                        |

### **Check running container**

```
sudo docker ps
```

Expected container information:

```
CONTAINER ID   IMAGE   STATUS        PORTS
xxxxxxxx       nginx   Up ...        0.0.0.0:8080->80/tcp
```

### **Access Nginx**

Open your browser:

```
http://localhost:8080
```

You should see the Nginx welcome page.

First container running

You have successfully installed Docker and launched your first Nginx container.

**If Ubuntu is running on a remote server or cloud VM:** use the server's reachable IP address instead of `localhost`, and configure the required firewall/security-group rules. Do not expose the service publicly without considering access restrictions.

## **13. Step 11 – Manage your first container**

Let's practise important container commands.

**Stop container:**

```
sudo docker stop my-nginx
```

**Check all containers:**

```
sudo docker ps -a
```

**Start container again:**

```
sudo docker start my-nginx
```

**Restart container:**

```
sudo docker restart my-nginx
```

**View container logs:**

```
sudo docker logs my-nginx
```

**Follow logs continuously:**

```
sudo docker logs -f my-nginx
```

Press `Ctrl + C` to stop following the logs. This does not stop the container.

**Remove container:**

```
sudo docker stop my-nginx
sudo docker rm my-nginx
```

The downloaded image remains available.

**Remove Nginx image:**

```
sudo docker rmi nginx
```

Only do this after removing containers that use the image.

## **14. Step 12 – Configure Docker without sudo (Optional)**

By default, Docker commands generally require administrator privileges on Linux.

For example:

```
sudo docker ps
```

You can configure your user to run Docker commands without typing `sudo` every time.

### **Step 1: Create Docker group**

```
sudo groupadd docker
```

If the group already exists, you can ignore the error.

### **Step 2: Add your user to Docker group**

```
sudo usermod -aG docker $USER
```

Explanation:

- `usermod` – Modify user account.
- `-a` – Append group membership.
- `-G` – Specify supplementary group.
- `$USER` – Current logged-in username.

### **Step 3: Apply group membership**

```
newgrp docker
```

Alternatively, log out and log in again.

### **Step 4: Verify group membership**

```
groups
```

You should see:

```
docker
```

### **Step 5: Test Docker**

```
docker ps
```

You should no longer need `sudo`.

Security warning

Membership in the Docker group grants highly privileged access and can effectively provide root-level control over the host. Only add trusted administrator users to this group. For production servers, consider using `sudo docker` or a suitably configured rootless Docker installation.

## **15. Docker installation architecture – Final view**

[🧠 Docker Images Explained (Layers, Caching & Reality)- Day3 | by Vijaykumarbangaru | Medium](https://images.openai.com/static-rsc-4/dCmzRrwx-66_kha9mqRcOPdv5cs8n5RrTUVgJ2ADTBNevxrje0PDqd6vrnqOpjIJeGe7BWkC8FkB6vqSBHOHo2ViY3RTHT_GLnLwZELbgDCJfVfcms4-eOMOzjYt8wLpo_mIp2cjbrow-It0iUy2d9FaleiGvkHrvzYN7ytebI8?purpose=inline)

[medium.com](https://medium.com/%40vijaykumarbangaru45/docker-images-explained-layers-caching-reality-day3-79b92ca4e963?utm_source=chatgpt.com)

Your Ubuntu 24.04 machine now has:

```
Ubuntu 24.04
     |
     v
Docker Engine
     |
     +---------------------+
     |                     |
     v                     v
 Docker CLI             Docker Daemon
                           |
                           v
                       containerd
                           |
                           v
                         runc
                           |
                           v
                    Docker Containers
                           |
                    +------+------+
                    |             |
                    v             v
                  Nginx        Other Apps
```

## **16. Real-time production troubleshooting**

Here are common issues you may face as a DevOps Engineer.

### **Issue 1: Docker service is not running**

Error:

```
Cannot connect to the Docker daemon
```

Troubleshooting:

```
sudo systemctl status docker
sudo systemctl start docker
sudo systemctl is-active docker
```

If the service fails to start:

```
sudo journalctl -u docker -n 100 --no-pager
```

This displays recent Docker service logs.

### **Issue 2: Permission denied**

Error:

```
permission denied while trying to connect to
the Docker daemon socket
```

Solution:

```
sudo docker ps
```

Or configure Docker group membership as explained earlier, understanding its security implications.

### **Issue 3: Port already allocated**

Error:

```
Bind for 0.0.0.0:8080 failed:
port is already allocated
```

Check which process is using port 8080:

```
sudo ss -ltnp | grep ':8080'
```

Alternatively, check Docker containers:

```
sudo docker ps
```

You can use another available host port:

```
sudo docker run -d \
--name my-nginx \
-p 8081:80 \
nginx
```

Access:

```
http://localhost:8081
```

### **Issue 4: Docker image pull failure**

Error:

```
Cannot connect to the Docker daemon
```

First check the Docker service:

```
sudo systemctl status docker
```

If the service is active but image pulling fails, check:

```
ping -c 4 google.com
getent hosts hub.docker.com
```

Also investigate proxy configuration, DNS, firewall and registry connectivity.

### **Issue 5: Docker disk space issue**

Check disk space:

```
df -h
```

Check Docker disk consumption:

```
sudo docker system df
```

Remove unused resources carefully:

```
sudo docker system prune
```

This removes unused containers, networks, dangling images and build cache. Review the confirmation prompt before proceeding.

Avoid using aggressive cleanup commands on production servers without checking what resources are required.

## **17. Day 3 hands-on project**

**Project: Deploy Nginx using Docker on Ubuntu 24.04**

Your objective is to deploy a web server inside a Docker container.

[Docker from Zero to Hero 🚀. A practical, engineer-oriented guide to… | by Moises Meza | Mar, 2026 | Medium](https://images.openai.com/static-rsc-4/xbF7lDG__FAuEAT_coJPg8UiUlDFxjqD4Zk6LVtCfIPXFs0mwxa4XLpjyYsoiWazf64lsuXOMYtNqkbeyd6tLyXHqQmWl9tuqj6KED3WwfEaDAvFPh0mLZa0QMVpISdojKixQR6eb08EKUY039PjlXlW31xdVle0YDzkzH1A1TY?purpose=inline)

[medium.com](https://medium.com/%40moises.meza/docker-from-zero-to-hero-bc7afa8977fa?utm_source=chatgpt.com)

Complete these steps:

```
# 1. Pull image
sudo docker pull nginx

# 2. Create container
sudo docker run -d \
--name department-web \
-p 8080:80 \
nginx

# 3. Verify container
sudo docker ps

# 4. Check logs
sudo docker logs department-web

# 5. Inspect container
sudo docker inspect department-web

# 6. Check resource usage
sudo docker stats --no-stream department-web

# 7. Stop container
sudo docker stop department-web

# 8. Start container
sudo docker start department-web

# 9. Remove container
sudo docker stop department-web
sudo docker rm department-web
```

**Project completion criteria:**

- Docker installed successfully.
- Docker service is active.
- Nginx image downloaded.
- Nginx container created.
- Nginx accessible through port 8080.
- Container stopped and restarted successfully.
- Container removed successfully.

## **18. Day 3 – 20 Docker interview questions and answers**

**Q1. How do you install Docker on Ubuntu 24.04?**

Add Docker's official APT repository, install Docker Engine packages and start the Docker service.

**Q2. What is Docker CE?**

Docker Community Edition is the Docker Engine distribution commonly installed using Docker's official repository.

**Q3. What is the Docker CLI package?**

`docker-ce-cli` provides the Docker command-line interface.

**Q4. What is containerd.io?**

It provides the containerd runtime component used by Docker Engine.

**Q5. How do you check Docker version?**

```
docker --version
```

**Q6. How do you check Docker service status?**

```
sudo systemctl status docker
```

**Q7. How do you start Docker service?**

```
sudo systemctl start docker
```

**Q8. How do you enable Docker at boot time?**

```
sudo systemctl enable docker
```

**Q9. How do you download an Nginx image?**

```
sudo docker pull nginx
```

**Q10. How do you check downloaded images?**

```
sudo docker images
```

**Q11. How do you run an Nginx container?**

```
sudo docker run -d --name my-nginx -p 8080:80 nginx
```

**Q12. What does&#x20;**`-d`**&#x20;mean in Docker?**

It runs the container in detached mode, in the background.

**Q13. What does&#x20;**`-p 8080:80`**&#x20;mean?**

It maps host port 8080 to container port 80.

**Q14. How do you check running containers?**

```
sudo docker ps
```

**Q15. How do you stop a container?**

```
sudo docker stop my-nginx
```

**Q16. How do you restart a container?**

```
sudo docker restart my-nginx
```

**Q17. How do you check container logs?**

```
sudo docker logs my-nginx
```

**Q18. How do you remove a container?**

```
sudo docker rm my-nginx
```

**Q19. What is the purpose of Docker Compose?**

Docker Compose defines and manages multi-container applications using a YAML configuration file.

**Q20. How do you troubleshoot Docker installation issues?**

Check Docker service status, Docker daemon logs, package installation, repository configuration, permissions and system resources.

## **19. Day 3 homework**

Perform these practical tasks on your Ubuntu 24.04 machine.

**Practical completion**

# **0/12**

Update Ubuntu packages

Add Docker official GPG key

Configure Docker APT repository

Install Docker Engine and CLI

Install containerd and Docker Compose plugin

Start and enable Docker service

Verify Docker version

Pull Nginx image

Run Nginx container on port 8080

Open Nginx in browser

Check container logs

Stop and restart container

## **20. Day 4 preview – Docker Images and Containers**

[Docker Image vs Container — Explained in Simple Terms | by Moinul Hossain | Feb, 2026 | Medium](https://images.openai.com/static-rsc-4/1oo3nIv-RbVLwtK55Yl4_7fuEwXSAZCuZwYaJyyXqUKvQ7pBBQcXLCDAy49e2j-a8G21TD62CMPpJHJNuSzFOP30lm_ID080Nk4vacLRkjgZGgDjhdslShXTG8FPr_yu3k6EY7zk6RCP8ruRVq4BUqrXs3ZAznTl8llC3ImACas?purpose=inline)

[medium.com](https://medium.com/%40moinulhossainmahim/docker-image-vs-container-explained-in-simple-terms-a69b4f05eb52?utm_source=chatgpt.com)

Tomorrow we will cover:

1. What is a Docker Image?
2. What is a Docker Container?
3. Image vs Container in detail.
4. Docker image layers.
5. Pull, list, inspect and remove images.
6. Create and manage containers.
7. Container naming and port mapping.
8. Interactive vs detached mode.
9. Container lifecycle commands.
10. Real-time Docker administration scenarios.

**Your practical task now:** Complete the Docker installation and run the Nginx container.

When you finish, share the output of:

```
docker --version
sudo systemctl status docker
sudo docker ps
sudo docker images
```

I can help troubleshoot any errors before we move to Day 4.
