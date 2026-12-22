# **Complete Docker Course – Day 2**

## **Docker Architecture – Deep Dive**

Beginner

Ubuntu 24.04

Theory + Practical

**Today's objective:** Understand how Docker works internally, how Docker Client communicates with Docker Daemon, how images are downloaded from Docker Hub, and how containers are created and started.

Yesterday (Day 1), we covered:

-   What is Docker?

-   Containers and Virtual Machines.

-   Docker Images and Containers.

-   Docker Engine basics.

-   Docker in DevOps.

Today we will understand the complete Docker architecture.

## **1\. What is Docker Architecture?**

Docker architecture is based on a client-server model.

It mainly contains:

1.  Docker Client

2.  Docker Daemon

3.  Docker REST API

4.  Docker Registry

5.  Docker Images

6.  Docker Containers

[Docker Architecture (What Actually Happens Internally)](https://images.openai.com/static-rsc-4/HijwLm0NbUIIgdg5KZRQ_TyKgB5yMCs-0uWhuZp6J8rs5evLerx-H4IZGCgjuCmorlaa_QLECqiPyccGTWrc8RcquwEmQeR5DgSrCRgZ7_BHX1RcFRshCmLmP02BZdIoVEnc2DPY-R2FdL4qA7MzSvlWJnVK7uVw_YMa-n9vlDc?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/docker-architecture-what-actually-happens-internally-safaetul-ahasan-bf30c?utm_source=chatgpt.com)

### **How does Docker architecture work?**

Suppose you execute:

```
docker run nginx
```

What happens internally?

1.  Docker Client receives your command.

2.  Docker Client communicates with Docker Daemon using the Docker API.

3.  Docker Daemon checks whether the Nginx image exists locally.

4.  If the image is unavailable, Docker pulls it from a registry.

5.  Docker Daemon creates a container.

6.  Docker starts the container.

7.  Nginx runs inside the container.

This is the basic Docker execution flow.

## **2\. Docker Client**

The Docker Client is the command-line interface (CLI) used to communicate with Docker Engine.

We interact with Docker using commands.

Examples:

```
docker --version
docker info
docker ps
docker images
docker run nginx
docker stop container_name
```

### **Explanation**

When you execute:

```
docker ps
```

The Docker Client sends a request to Docker Daemon.

Docker Daemon returns the list of running containers.

**Real-time DevOps example:**

You are working as a DevOps Engineer.

Your manager asks:

"Please check which application containers are currently running on the production server."

You execute:

```
docker ps
```

The command displays the running containers.

## **3\. Docker Daemon**

Docker Daemon is a background service responsible for managing Docker objects.

The daemon process is:

```plaintext
dockerd
```

It manages:

-   Docker images.

-   Containers.

-   Networks.

-   Volumes.

-   Container lifecycle.

-   Image building.

### **Docker Daemon service**

On Ubuntu Linux, the service is generally called:

```plaintext
docker.service
```

You can check it using:

```
systemctl status docker
```

Start the Docker service:

```
sudo systemctl start docker
```

Stop the Docker service:

```
sudo systemctl stop docker
```

Restart the Docker service:

```
sudo systemctl restart docker
```

Enable Docker during system startup:

```
sudo systemctl enable docker
```

Check whether it is enabled:

```
systemctl is-enabled docker
```

**Note:** Docker is not installed on your system yet, so these service commands will become usable after Day 3 installation.

## **4\. Docker REST API**

Docker Client and Docker Daemon communicate through the Docker Engine API.

The API allows the client to request operations such as:

-   Creating containers.

-   Starting containers.

-   Stopping containers.

-   Listing images.

-   Creating networks.

-   Managing volumes.

### **Architecture**

```plaintext
        Docker Client
              |
              |
              v
        Docker REST API
              |
              |
              v
        Docker Daemon
          (dockerd)
              |
      +-------+-------+
      |       |       |
      v       v       v
    Images Containers Networks
              |
              v
           Volumes
```

For example:

```
docker ps
```

The client sends a request to the daemon through the API, and the daemon returns container information.

## **5\. Docker Registry**

A Docker Registry is a storage and distribution service for Docker images.

Think of it as a central location where Docker images are stored.

[Container Registry 101: What You Need to Know | Wiz](https://images.openai.com/static-rsc-4/k5DhEkCrBlifkG9qAuxTSsZMttl0eCSqtOtSlwZmAfha3Lj_sPfqYcIvRD5Ib7lJiICNSSJLSxyBkngMwECVFsFy5gUnOJBjuaEFPM6ycgT_cgIpMv4buM3ew6PbPAuCuiFAu8l_tJxk6N0Aecc1x5763g0LxUF48B3te3naTa0?purpose=inline)

[wiz.io](https://www.wiz.io/academy/container-security/container-registries?utm_source=chatgpt.com)

Examples of registries:

-   Docker Hub

-   Amazon Elastic Container Registry (Amazon ECR)

-   Azure Container Registry (ACR)

-   Google Artifact Registry

-   Private Docker Registry

### **What is Docker Hub?**

Docker Hub is a popular image registry.

Official website:

[Docker Hub](https://hub.docker.com/?utm_source=chatgpt.com)

You can find images such as:

-   Nginx

-   Ubuntu

-   MySQL

-   Redis

-   Python

-   Java

-   Tomcat

For example:

```
docker pull nginx
```

This command downloads the Nginx image from the configured registry, normally Docker Hub if no other registry is specified.

### **Real-time scenario**

Your company has a Java application.

The DevOps team builds a Docker image and pushes it to a private registry.

The production server pulls that image and runs the application.

```plaintext
Development Server
       |
       v
 Build Docker Image
       |
       v
 Private Registry
       |
       v
 Production Server
       |
       v
 Run Docker Container
```

## **6\. What is Container Runtime?**

A container runtime is responsible for running containers.

Docker Engine uses several components in its runtime architecture.

Important components include:

-   `containerd`

-   `runc`

### **containerd**

`containerd` manages container lifecycle operations, including image management and container execution coordination.

### **runc**

`runc` is a low-level container runtime that creates and runs containers according to OCI specifications.

### **Simplified architecture**

```plaintext
Docker Client
     |
     v
Docker Daemon
     |
     v
 containerd
     |
     v
    runc
     |
     v
Running Container
```

**Interview point:** Docker Engine is not simply one executable. It uses multiple components working together to manage containers.

## **7\. What happens internally when you execute** `docker run nginx`**?**

This is one of the most important Docker interview topics.

[Architecture of Docker - GeeksforGeeks](https://images.openai.com/static-rsc-4/JKORPIT6M4NK11g5urqggk9rHaQDlHjVENvGz5cHM_nq1mDyuWwVljodMDCrypj_AiT8vW_AdNclqCr-JKlzAmNaCq_q7xUDhZYIOGvTo7PGTCx_UQ-6QZ5Yafqpg6sWYTN_NP0ldvpAKOdEPZYrIreY_XeigCeXi2hpdqKPuJ4?purpose=inline)

[geeksforgeeks.org](https://www.geeksforgeeks.org/devops/architecture-of-docker/?utm_source=chatgpt.com)

Let's understand step by step.

**Step 1: Execute the command**

```
docker run nginx
```

**Step 2: Docker Client**

The Docker CLI receives the command and sends the request to Docker Daemon.

**Step 3: Docker Daemon**

The daemon checks whether the requested Nginx image is available locally.

**Step 4: Image download**

If the image is not available locally, Docker pulls it from the configured registry.

**Step 5: Container creation**

Docker creates a new container using the Nginx image.

**Step 6: Container startup**

Docker starts the container.

**Step 7: Application execution**

Nginx starts running inside the container.

### **Important commands**

```
# Download image
docker pull nginx

# Create and start container
docker run nginx

# Display running containers
docker ps

# Display all containers
docker ps -a

# Display downloaded images
docker images
```

We will execute these commands after installing Docker on Day 3.

## **8\. Docker architecture – Real-time project example**

Let's take a real-time project from your DevOps environment.

**Project: Department Management Application**

Technology stack:

-   Java 17

-   Maven

-   Tomcat 10.1

-   Docker

-   Jenkins

-   GitHub

### **Application architecture**

[#devops #docker #ansible #jenkins #aws #dockerhub #maven #tomcat #webappdeployment #ci\_cd #infrastructureascode #automation | Veeresh Dhaigond](https://images.openai.com/static-rsc-4/qSjSAUI0yW0zmUgl-KVUO5BIgBW2i4s2ar8XkvncFkti_js4tlZWlyQA5sa4YDTx7Se0I9fUOURhNV0JF36tiOOGnY5t5CySd2lNB79MgZJ1s5sojgJjKGL-0iuk84mzee45I78Lauezg1Y9bw8kJMnSb3zKT9IOh4_VJei8y3o?purpose=inline)

[linkedin.com](https://www.linkedin.com/posts/veeresh-dhaigond-5868922a0_devops-docker-ansible-activity-7262062328399962112-z9X8?utm_source=chatgpt.com)

### **Deployment flow**

| Step | Component | Responsibility |
| --- | --- | --- |
| 1 | Developer | Writes Java code |
| 2 | GitHub | Stores source code |
| 3 | Jenkins | Executes CI/CD pipeline |
| 4 | Maven | Builds WAR file |
| 5 | Dockerfile | Defines image build instructions |
| 6 | Docker Engine | Builds Docker image |
| 7 | Docker Registry | Stores the image |
| 8 | Production Server | Runs Docker container |
| 9 | Tomcat | Runs Java web application |

### **What happens when the application fails?**

Suppose your manager reports:

"The Department Management application is not accessible."

As a DevOps Engineer, you investigate:

```
# Check running containers
docker ps

# Check all containers
docker ps -a

# Check container logs
docker logs department-app

# Check container details
docker inspect department-app

# Check Docker service
systemctl status docker
```

These commands help identify whether the container is running, stopped, unhealthy, or experiencing application errors.

We will practise troubleshooting in detail on Day 22.

## **9\. Docker architecture components – Comparison**

| Component | Main responsibility |
| --- | --- |
| Docker Client | Accepts user commands |
| Docker Daemon | Manages Docker objects |
| Docker REST API | Communication interface |
| Docker Registry | Stores Docker images |
| Docker Image | Template for containers |
| Docker Container | Runs applications |
| containerd | Manages container lifecycle |
| runc | Creates and runs containers |

## **10\. Ubuntu 24.04 – Day 2 practical exercises**

Since Docker installation is scheduled for Day 3, today we will inspect your system and understand the service-management commands.

### **Practical 1: Check Docker executable**

```
which docker
```

If Docker is not installed, you may receive no output.

### **Practical 2: Check Docker daemon executable**

```
which dockerd
```

This checks whether the Docker daemon executable is available in your PATH.

### **Practical 3: Check containerd**

```
which containerd
```

This checks whether containerd is installed and available in your PATH.

### **Practical 4: Check Docker service**

```
systemctl status docker
```

Expected before installation:

```plaintext
Unit docker.service could not be found.
```

### **Practical 5: Check Docker-related processes**

```
ps -ef | grep -E 'dockerd|containerd'
```

This searches for Docker daemon and containerd processes.

### **Practical 6: Check operating system**

```
cat /etc/os-release
```

### **Practical 7: Check system architecture**

```
uname -m
```

### **Practical 8: Check available disk space**

```
df -h
```

### **Practical 9: Check network connectivity**

```
ping -c 4 google.com
```

This checks whether your machine can reach the internet using ICMP.

### **Practical 10: Check DNS resolution**

```
getent hosts hub.docker.com
```

This checks whether your system can resolve the Docker Hub hostname.

**Day 2 practical commands summary**

```
which docker
which dockerd
which containerd
systemctl status docker
ps -ef | grep -E 'dockerd|containerd'
cat /etc/os-release
uname -m
df -h
ping -c 4 google.com
getent hosts hub.docker.com
```

Some commands may return no result because Docker is not installed yet. That is expected.

## **11\. Real-time production troubleshooting scenarios**

### **Scenario 1: Docker service is stopped**

**Problem:** Containers cannot be managed because the Docker daemon is unavailable.

Check:

```
sudo systemctl status docker
```

If installed but stopped:

```
sudo systemctl start docker
```

Verify:

```
sudo systemctl is-active docker
```

Expected:

```plaintext
active
```

### **Scenario 2: Docker image is unavailable**

**Problem:** Your application deployment fails because the required image is not present locally.

Check:

```
docker images
```

Download the required image:

```
docker pull nginx
```

### **Scenario 3: Container is not running**

Check:

```
docker ps -a
```

If the container is stopped, inspect its logs:

```
docker logs container_name
```

### **Scenario 4: Docker Hub is unreachable**

Check network connectivity:

```
ping -c 4 hub.docker.com
```

Check DNS:

```
getent hosts hub.docker.com
```

Also investigate proxy settings, firewall rules and registry availability where applicable.

## **12\. Day 2 exercises with solutions**

Try answering these without looking at the answers first.

**Exercise 1:** Which component accepts Docker commands?

Answer: Docker Client.

**Exercise 2:** Which component manages containers and images?

Answer: Docker Daemon.

**Exercise 3:** Which component stores Docker images?

Answer: Docker Registry.

**Exercise 4:** What is the purpose of containerd?

Answer: It manages container lifecycle operations.

**Exercise 5:** What is the purpose of runc?

Answer: It creates and runs containers using OCI specifications.

**Exercise 6:** What happens if an Nginx image is not available locally?

Answer: Docker attempts to pull it from the configured registry.

**Exercise 7:** Which command displays running containers?

```
docker ps
```

**Exercise 8:** Which command displays all containers?

```
docker ps -a
```

**Exercise 9:** Which command displays Docker images?

```
docker images
```

**Exercise 10:** Which command checks Docker service status?

```
systemctl status docker
```

## **13\. Docker Day 2 – 20 interview questions and answers**

**Q1. Explain Docker architecture.**

Docker uses a client-server architecture consisting of Docker Client, Docker Daemon, REST API and Registry.

**Q2. What is Docker Client?**

Docker Client is the CLI used to send commands and requests to Docker Engine.

**Q3. What is Docker Daemon?**

Docker Daemon is a background service responsible for managing Docker images, containers, networks and volumes.

**Q4. How does Docker Client communicate with Docker Daemon?**

Through the Docker Engine API, commonly using a Unix socket on Linux.

**Q5. What is Docker REST API?**

It is an API that allows clients and other applications to interact with Docker Engine.

**Q6. What is Docker Registry?**

A Docker Registry is a service used to store and distribute Docker images.

**Q7. What is Docker Hub?**

Docker Hub is a widely used cloud-based Docker image registry.

**Q8. What happens when you execute** `docker run nginx`**?**

Docker checks for the image, pulls it if necessary, creates a container and starts it.

**Q9. What is dockerd?**

`dockerd` is the Docker daemon executable.

**Q10. What is containerd?**

Containerd is a container runtime component responsible for managing container lifecycle operations.

**Q11. What is runc?**

runc is a low-level OCI-compliant runtime used to create and run containers.

**Q12. What is the difference between containerd and runc?**

Containerd manages container lifecycle operations, while runc performs low-level container creation and execution.

**Q13. Can Docker run without Docker Hub?**

Yes. Docker can use locally available images or images from other registries.

**Q14. What happens if Docker Daemon stops?**

Normal Docker Engine management operations become unavailable, and running containers may continue running depending on configuration and circumstances.

**Q15. How do you check Docker service status?**

```
systemctl status docker
```

**Q16. How do you start Docker Daemon?**

```
sudo systemctl start docker
```

**Q17. How do you check running Docker containers?**

```
docker ps
```

**Q18. How do you check all Docker containers?**

```
docker ps -a
```

**Q19. Can we use a private registry instead of Docker Hub?**

Yes. Organizations commonly use Amazon ECR, Azure Container Registry and private registries.

**Q20. Explain Docker architecture with a real-time example.**

When a DevOps engineer executes `docker run nginx`, Docker Client sends a request to Docker Daemon. The daemon checks the local image, pulls it from a registry if necessary, creates the container and starts Nginx.

## **14\. Day 2 knowledge assessment**

Test your understanding.

**5-question quiz**

Day 2

**1****.** **Which component manages Docker containers?**

Docker Client

Docker Daemon

Docker Hub

Git

**2****.** **Which command displays running containers?**

docker images

docker pull

docker ps

docker build

**3****.** **Which component stores Docker images?**

Docker Registry

Docker Client

Docker Daemon

runc

**4****.** **What is runc?**

Image registry

Low-level container runtime

Docker CLI

Monitoring tool

**5****.** **How does Docker Client communicate with Docker Daemon?**

SSH only

FTP

Docker Engine API

SMTP

Submit answers

## **15\. Day 2 revision checklist**

**Learning progress**

## **0****/10**

Understand Docker Client

Understand Docker Daemon

Understand Docker REST API

Understand Docker Registry and Docker Hub

Understand containerd and runc

Understand docker run execution flow

Understand Docker architecture diagram

Practise Ubuntu diagnostic commands

Complete 20 interview questions

Complete knowledge assessment

## **Day 3 – Docker installation on Ubuntu 24.04**

[Установка Docker Engine и Docker Compose на Ubuntu 24.04 | Zomro](https://images.openai.com/static-rsc-4/-nMI6GfMPbvhTcQ8XypCisHt2bJRGXKPVmnfo_IZbtX8h8z5XHQY9I5hwkJHI2wGSNyWiUPOQGutjxY04EyR-jXtUp6EwGy75DHpTfSqSEeoGznPT6pwve-i_t_oHbIuZeVAbKES3pVacZBsby0I53hb-jZCF1kARYkN1di_YNA?purpose=inline)

**Next lesson: Docker installation and configuration**

-   Configure Docker's official APT repository.

-   Install Docker Engine.

-   Install Docker CLI.

-   Install containerd.

-   Start and enable Docker service.

-   Verify Docker installation.

-   Run your first Nginx container.

**Your Day 2 homework:** Practise explaining Docker Client, Docker Daemon, Docker Registry and containerd without referring to the notes.

When ready, type **Day 3** to start the complete Docker installation practical on Ubuntu 24.04.
