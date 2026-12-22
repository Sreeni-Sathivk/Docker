# **Complete Docker Course – Day 1**

## **Introduction to Docker and Containers**

Beginner level

Ubuntu 24.04

30-day course

**Today's topic:** Introduction to Docker, Containers, Docker architecture fundamentals and why companies use Docker in real-time DevOps projects.

**Day 1 objective:** By the end of today's lesson, you should understand what Docker is, why it is needed, how containers work, and how Docker fits into a DevOps project.

## **1\. What is Docker?**

[New Docker Enterprise 3.0 Expands Platform to Drive High-Velocity Application Innovation from the Desktop to the Cloud](https://images.openai.com/static-rsc-4/MJFtR50Nmp2mWexVSH_it6kjpam__RNx96A5hlb_yFVlBbMm5Wbk9CHP87x_SdZzTy2Mh1RM-gZVyeAOlE7gXQwOLIfEHDDyQ7_WHQm9Yaz9xVYQ8Yzn3PJH4rUMOoRYbh5DMbNZfl6xGELuq0Gr2zyhiG9OqDxdmAUf_NBImIU?purpose=inline)

[prnewswire.com](https://www.prnewswire.com/news-releases/new-docker-enterprise-3-0-expands-platform-to-drive-high-velocity-application-innovation-from-the-desktop-to-the-cloud-300840860.html?utm_source=chatgpt.com)

**Docker is an open-source platform used to build, package, ship and run applications inside containers.**

Docker helps developers and DevOps engineers package an application along with its required dependencies, libraries, configurations and runtime environment.

This package can run consistently across different environments.

### **Simple example**

Suppose you developed a Java application on your laptop.

Your application requires:

-   Java 17

-   Maven

-   Tomcat

-   Application libraries

-   Configuration files

You deploy the same application on a production server, but it fails because the production environment has a different Java version or missing dependencies.

This is commonly called:

**"It works on my machine, but it doesn't work on the server."**

Docker helps reduce this problem by packaging the application and its required runtime environment into a container image.

## **2\. Why do we need Docker?**

Before Docker became widely adopted, organizations commonly deployed applications directly on physical servers or virtual machines.

Consider this real-time scenario.

### **Scenario: Traditional application deployment**

An organization has three environments:

| Environment | Server | Application |
| --- | --- | --- |
| Development | Dev server | Java application |
| Testing | Test server | Java application |
| Production | Prod server | Java application |

The development team uses Java 17, but the production server has Java 11.

The application works in development but fails in production.

**Problems:**

1.  Different software versions.

2.  Missing dependencies.

3.  Configuration differences.

4.  Deployment failures.

5.  Difficult rollback procedures.

6.  More time spent troubleshooting.

### **How Docker solves this**

Docker packages the application and its required runtime into an image.

[Docker: A Guide for PMs. This essay is featured in October… | by Irene Yu | Medium](https://images.openai.com/static-rsc-4/eZibK79kzWKodm9HR5aUqPSku1Rral1dB4SPIieg2JyDWAPBCRxgIRPKE7R9cXlA6jSVOXhlbFqwq7612dN_MXGsf_W9S2ZqRc7WHDVP5VknBpeEQJ-c8er93LCP4DBX6YHD0lUDTp5XwTomXvLb1jjWvnCTru5a0T9wpEJnPmc?purpose=inline)

[iamireneyu.medium.com](https://iamireneyu.medium.com/docker-a-guide-for-pms-6aede8b97f8e?utm_source=chatgpt.com)

The same image can be used in development, testing and production, with environment-specific configuration supplied separately.

**Important:** Docker improves consistency, but it does not automatically guarantee that every environment behaves identically. Networking, permissions, secrets, external services and configuration still matter.

## **3\. What is a Container?**

A container is an isolated environment used to run an application and its processes.

A container includes or uses:

-   Application code

-   Runtime dependencies

-   Libraries

-   Application configuration

-   Required filesystem content

Containers share the host operating system's kernel, while providing process and resource isolation.

### **Real-time example**

Suppose you want to run three applications:

-   Application 1: Java

-   Application 2: Python

-   Application 3: Nginx

You can run them in separate containers on the same Ubuntu server.

[Development Containers in Education: A Guide for Instructors](https://images.openai.com/static-rsc-4/RNj5RlITKPXgHTo1T57eU6XglfGlGUsnK9PpQg5vyY6dJiZvv6QJ5yxuiBTjMicW7C6WRq40wseJXXsugdcbmgAxmNsWtJNpsCk5VSNQtc0NeYjT9h8nD1agufzATGYeW7evAuGWwH642VCWZCVK8wIcj0m9EuP7ZBSGppPfFVE?purpose=inline)

[code.visualstudio.com](https://code.visualstudio.com/blogs/2020/07/27/containers-edu?utm_source=chatgpt.com)

Each container can have its own application runtime and dependencies.

## **4\. What is the difference between Docker and Virtual Machines?**

This is one of the most important Docker interview questions.

[ThousandEyes Uses Docker to Deploy Enterprise & Cloud Agents](https://images.openai.com/static-rsc-4/Rjem_Eovqb5sXvtDUFRahLLnH7soA_OBQ2ge7wP9buPFS1neTTSWV5qtwfLlvU67i4Kc_2ZBEqCZV9BjD_2hbnNVUbvV-1rxRzxxi7fT_12W_r7sEtHSWd9PT8P5PY9i_Qb0nL2AX1SZkJOCY4OgDHPCNLtxGlUcaOcWQtNataE?purpose=inline)

[thousandeyes.com](https://www.thousandeyes.com/blog/thousandeyes-docker-enterprise-agents?utm_source=chatgpt.com)

| Docker containers | Virtual machines |
| --- | --- |
| Share host OS kernel | Each VM runs a guest OS |
| Generally lightweight | Generally heavier |
| Usually start quickly | Usually take longer to boot |
| Less resource overhead | More resource overhead |
| Isolated processes | Separate virtualized machines |
| Container image | VM image |

### **Virtual machine architecture**

```plaintext
Physical Server
      |
      v
Host Operating System
      |
      v
Hypervisor
      |
      +----------------+
      |                |
      v                v
    VM 1             VM 2
      |                |
  Guest OS          Guest OS
      |                |
  Application       Application
```

### **Docker container architecture**

```plaintext
Physical Server
      |
      v
Host Operating System
      |
      v
Docker Engine
      |
      +------------------+
      |        |         |
      v        v         v
   Docker    Docker    Docker
 Container  Container  Container
      |        |         |
    Java     Python    Nginx
```

**Remember:** A container is not a lightweight virtual machine. It uses operating-system-level isolation rather than booting a separate guest OS.

## **5\. What is Docker Engine?**

Docker Engine is the core technology used to build and run containers.

It includes important components such as:

1.  Docker Daemon (`dockerd`)

2.  Docker Client (`docker`)

3.  Docker APIs

4.  Container runtime components

### **Docker architecture diagram**

[Understanding Docker Architecture: Docker Client, Docker Daemon, Docker Host, Registry, Images, Containers & Volumes](https://images.openai.com/static-rsc-4/N5NYsw3zmgDmph10aYv7dU4PXfImKXkNTi5f-t4xnOXwkw5wsu53tm_j2WI2ZsBTjX0zJOupfRgMYyGCy_mrKwR_NFbc-QRX5iVdMJHKy730_q7x2dG6MseU5LquGr2LrcjwX-No5FzF-NYFqew7IxK1whtsZWLPiKECwPTLntE?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/understanding-docker-architecture-client-daemon-host-registry-rlfac?tl=en&utm_source=chatgpt.com)

### **Component explanations**

**A. Docker Client**

The Docker client is the command-line interface through which we interact with Docker.

Example:

```
docker run nginx
```

You type this command in the terminal.

**B. Docker Daemon**

Docker Daemon is a background service that manages Docker objects such as:

-   Containers

-   Images

-   Networks

-   Volumes

Its service name on Linux is generally `docker`.

**C. Docker Registry**

A Docker Registry stores and distributes Docker images.

Example: Docker Hub.

**D. Docker Images**

An image is a read-only template used to create containers.

**E. Docker Containers**

A container is a running or stopped instance created from an image.

## **6\. What is a Docker Image?**

A Docker image is a packaged, read-only template used to create containers.

For example:

-   Nginx image

-   Ubuntu image

-   MySQL image

-   Python image

-   Java image

-   Tomcat image

[A beginner's guide to Python containers | Red Hat Developer](https://images.openai.com/static-rsc-4/hEWNV3H_kf9tRJag6aDdlBJg1R-wEgo_lShlhEpMOoAcIjwL52Rk-mzoA0K1pGREmCex81HHsaH0tgX8eOHfpQc1dM77MypZKlxpmYBcTmawRVExLStiLte95wmbz4lBnx6EI8vj4pg-JJPSU3oTAn79T35vDQwySQt35aVKJ3E?purpose=inline)

[developers.redhat.com](https://developers.redhat.com/articles/2023/09/05/beginners-guide-python-containers?utm_source=chatgpt.com)

Consider this example:

```plaintext
Java Application
       |
       v
Application Libraries
       |
       v
Java 17 Runtime
       |
       v
Ubuntu Base Image
       |
       v
Docker Image
       |
       v
Docker Container
```

You will learn Docker image layers and Dockerfile creation in detail on Days 6–10.

## **7\. Docker Image vs Docker Container**

| Docker Image | Docker Container |
| --- | --- |
| Template | Instance of an image |
| Read-only base | Has a writable container layer |
| Used to create containers | Runs an application |
| Can create many containers | Each container is a separate instance |
| Stored locally or in registry | Managed by Docker Engine |

**Example:**

Think about a Java application image as a class in Python or Java.

A container is similar to an object created from that class. This is only an analogy, but it helps understand the relationship.

## **8\. Docker lifecycle**

[Docker Run vs Start vs Create: Difference Explained](https://images.openai.com/static-rsc-4/9P3EmhhHWx1wfXgA87kymwq4GA5QEwIuAfjBUXZHW56n9RvDwGI1VxEeP5vtrGRRSKdxHjqB0U0iebh-JLbmAUFlPNRkhj8zcBt-XtR_SrWn5u02m9lA-f0LVnZYCeuJmEcjl823txSEOPSFzWntVmj1XRx2mXnEmHOCN4FfpRQ?purpose=inline)

[linuxhandbook.com](https://linuxhandbook.com/docker-run-vs-start-vs-create/?utm_source=chatgpt.com)

Typical Docker lifecycle:

1.  Pull an image from a registry.

2.  Create a container from the image.

3.  Start the container.

4.  Run the application.

5.  Stop the container.

6.  Restart when required.

7.  Remove the container when no longer needed.

For example:

```
docker pull nginx
docker create --name my-nginx nginx
docker start my-nginx
docker stop my-nginx
docker rm my-nginx
```

We will practise these commands hands-on on Day 5.

## **9\. Docker in the DevOps lifecycle**

Docker is an important technology in modern DevOps environments.

[DevOps Tools Landscape: Essential Tools for the DevOps Lifecycle | Satish Andukuri posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/25eLm54vbMOKpwUnQkx1FV42DuzwbKV5yRAHwcjbgmfvVJ01JfOeC3vf78FzG4oZahvAc-keJ3JwWUszXZ1VCX2BYUCxw-citlmU9AY5smVQmU15Dar68wVrusAIpVUeWnqCVhHQc2WJP10R1Q9VRkqtSWzxdVQkuFHbitNDpTY?purpose=inline)

[linkedin.com](https://www.linkedin.com/posts/satish-andukuri-a5b197241_devops-devopstools-cicd-activity-7410308001011757056-Mh7N?utm_source=chatgpt.com)

Consider a real-time Java application deployment.

| Stage | Tool | Activity |
| --- | --- | --- |
| Code | Git/GitHub | Developer commits code |
| Build | Maven | Build Java application |
| CI | Jenkins | Automate build and testing |
| Package | Docker | Create Docker image |
| Store | Docker Hub | Store Docker image |
| Deploy | Docker | Run container |
| Monitor | Monitoring tools | Monitor application |

### **Real-time project example**

Suppose your company has a Department Management application.

The developer pushes Java code to GitHub.

Jenkins downloads the code, Maven builds a WAR file, and Docker packages the application with Tomcat.

The Docker image is pushed to a registry and deployed to the production environment.

```plaintext
Developer
    |
    v
GitHub Repository
    |
    v
Jenkins Pipeline
    |
    v
Maven Build
    |
    v
WAR File
    |
    v
Docker Image
    |
    v
Docker Registry
    |
    v
Production Docker Container
    |
    v
Department Management Application
```

We will build this project during Days 26–30.

## **10\. Ubuntu 24.04 – Day 1 practical session**

Since Docker is not installed on your Ubuntu machine, today we will first inspect your Linux environment.

We will install Docker on Day 3.

### **Step 1: Open Ubuntu terminal**

Open your Ubuntu terminal.

Shortcut:

```
Ctrl + Alt + T
```

### **Step 2: Check Ubuntu version**

Command:

```
cat /etc/os-release
```

Expected output should contain:

```plaintext
NAME="Ubuntu"
VERSION="24.04 LTS (Noble Numbat)"
```

**Explanation:**

-   `cat` – Displays file contents.

-   `/etc/os-release` – Contains operating system information.

-   `24.04` – Ubuntu version.

### **Step 3: Check Linux kernel version**

```
uname -r
```

Example output:

```plaintext
6.8.0-xx-generic
```

The Linux kernel provides the underlying operating-system functionality that containers use.

### **Step 4: Check system architecture**

```
uname -m
```

Expected output on a typical 64-bit Intel or AMD system:

```plaintext
x86_64
```

### **Step 5: Check CPU information**

```
lscpu
```

This displays:

-   CPU architecture

-   Number of CPUs

-   CPU cores

-   Threads

-   CPU model

### **Step 6: Check available RAM**

```
free -h
```

Example:

```plaintext
               total        used        free
Mem:            7.6Gi       2.0Gi       3.5Gi
Swap:           2.0Gi       0.0Gi       2.0Gi
```

The `-h` option displays human-readable units.

### **Step 7: Check disk space**

```
df -h
```

This command displays filesystem disk usage.

Docker images, containers and volumes consume disk space.

### **Step 8: Check whether Docker is installed**

```
docker --version
```

Because Docker is not installed yet, you may receive:

```plaintext
Command 'docker' not found
```

This is expected in your current setup.

### **Step 9: Check whether Docker service exists**

```
systemctl status docker
```

You may see:

```plaintext
Unit docker.service could not be found.
```

This is also expected because Docker has not been installed.

### **Step 10: Check available virtualization information**

```
systemd-detect-virt
```

This can help identify whether Ubuntu is running inside a virtual machine or certain other environments.

### **Practical command summary**

| Command | Purpose |
| --- | --- |
| `cat /etc/os-release` | OS information |
| `uname -r` | Kernel version |
| `uname -m` | CPU architecture |
| `lscpu` | CPU information |
| `free -h` | RAM information |
| `df -h` | Disk space |
| `docker --version` | Docker version |
| `systemctl status docker` | Docker service status |
| `systemd-detect-virt` | Virtualization detection |

## **11\. Important Docker terminology**

Learn these terms before moving to Day 2.

| Term | Meaning |
| --- | --- |
| Docker | Containerization platform |
| Container | Isolated application execution environment |
| Image | Template used to create containers |
| Dockerfile | Instructions to build an image |
| Docker Engine | Technology that manages containers |
| Docker Daemon | Background Docker service |
| Docker Client | CLI used to communicate with Docker |
| Docker Hub | Public container image registry |
| Registry | Image storage and distribution service |
| Volume | Persistent container data storage |
| Network | Communication between containers and other systems |
| Docker Compose | Tool to define and run multi-container applications |

## **12\. Real-time DevOps scenario**

**Scenario: Java application deployment failure**

You are working as a DevOps Engineer in an organization.

The development team reports:

"Our Java application is working on the development server, but it is failing on the production server."

### **Traditional troubleshooting**

You check:

1.  Java version.

2.  Tomcat version.

3.  Environment variables.

4.  Required libraries.

5.  Application configuration.

6.  Operating-system dependencies.

You discover that the development and production environments have different runtime configurations.

### **Docker-based solution**

The development team builds a Docker image containing the required Java runtime and application dependencies.

The DevOps team deploys that same image to testing and production.

Benefits:

-   More consistent application environments.

-   Easier application packaging.

-   Repeatable deployments.

-   Easier version management.

-   Simplified application rollback when previous images are retained.

**Interview scenario answer:**

"As a DevOps Engineer, I use Docker to containerize applications with their required dependencies. This helps maintain consistency across development, testing and production environments and reduces environment-related deployment issues."

## **13\. Hands-on exercises with solutions**

Try these exercises on your Ubuntu 24.04 terminal.

**Exercise 1:** Find your Ubuntu version.

Solution:

```
lsb_release -a
```

**Exercise 2:** Find your Linux kernel version.

Solution:

```
uname -r
```

**Exercise 3:** Find available memory.

Solution:

```
free -h
```

**Exercise 4:** Find available disk space.

Solution:

```
df -h
```

**Exercise 5:** Find your CPU architecture.

Solution:

```
uname -m
```

**Exercise 6:** Check whether Docker is installed.

Solution:

```
docker --version
```

**Exercise 7:** Explain the difference between an image and a container.

Solution:

-   Image: Read-only template.

-   Container: Instance created from an image.

**Exercise 8:** Explain why Docker is useful in DevOps.

Solution:

Docker packages applications with dependencies, improves deployment consistency and supports automated CI/CD workflows.

## **14\. Docker Day 1 – Interview questions and answers**

Here are 20 important beginner-level interview questions.

**Q1. What is Docker?**

Docker is an open-source platform used to build, package, distribute and run applications inside containers.

**Q2. What is containerization?**

Containerization is the process of packaging an application and its dependencies into an isolated execution environment called a container.

**Q3. What is a Docker container?**

A Docker container is an isolated environment created from a Docker image to run an application.

**Q4. What is a Docker image?**

A Docker image is a read-only template containing application code, dependencies and instructions required to create containers.

**Q5. What is Docker Engine?**

Docker Engine is the core containerization technology used to build and run Docker containers.

**Q6. What is Docker Daemon?**

Docker Daemon is a background service that manages Docker images, containers, networks and volumes.

**Q7. What is Docker Client?**

Docker Client is the command-line interface used to communicate with Docker Daemon.

**Q8. What is Docker Hub?**

Docker Hub is a cloud-based registry used to store and distribute Docker images.

**Q9. What is the difference between Docker and a virtual machine?**

Docker containers share the host OS kernel, whereas virtual machines run their own guest operating systems.

**Q10. Can we run multiple containers on one server?**

Yes. We can run multiple containers on one server, depending on available resources and configuration.

**Q11. What is a Dockerfile?**

A Dockerfile is a text file containing instructions to build a Docker image.

**Q12. What is the difference between an image and a container?**

An image is a template, whereas a container is an instance created from that template.

**Q13. What is container isolation?**

Container isolation separates application processes, filesystem views, networking and other resources from other containers and the host.

**Q14. What is a Docker Registry?**

A Docker Registry is a service used to store and distribute Docker images.

**Q15. What is the use of Docker in DevOps?**

Docker helps standardize application packaging and supports consistent deployment across different environments.

**Q16. What is the Docker container lifecycle?**

A container can be created, started, stopped, restarted and removed.

**Q17. Can we create multiple containers from one Docker image?**

Yes. One image can be used to create multiple independent containers.

**Q18. What is the difference between Docker and Kubernetes?**

Docker is a container platform, while Kubernetes is a container orchestration platform used to manage containerized workloads across clusters.

**Q19. Does Docker require a separate operating system for every container?**

No. Containers generally share the host operating-system kernel.

**Q20. How does Docker solve the "works on my machine" problem?**

Docker packages an application with its runtime dependencies into an image, helping reproduce a consistent execution environment across different systems.

## **15\. Day 1 revision checklist**

**Your Day 1 progress**

### **0****/****10**

Understand what Docker is

Understand containerization

Understand Docker vs Virtual Machines

Understand Docker Engine architecture

Understand Docker Image vs Container

Understand Docker lifecycle

Understand Docker Hub and Registry

Understand Docker in CI/CD

Execute Ubuntu system-check commands

Practise all 20 interview questions

### **Homework**

Before starting Day 2, answer these questions:

1.  What is Docker?

2.  Why do we need containers?

3.  What is the difference between Docker Image and Container?

4.  What is Docker Daemon?

5.  How does Docker help a DevOps Engineer?

### **What you will learn on Day 2**

[Day 27: 🤖 The Automation Engine: CI/CD Pipelines with Docker & GitHub Actions | by Garlapati Nikesh Reddy | Feb, 2026 | Medium](https://images.openai.com/static-rsc-4/WrYSLUX4CMMZAAlfq9s7Iy5pJ_acqfVGrF__NUq-p85msy9KFlzzrGnc52eQ8BuwpwNG1q6-WMElrJx09j_CGL41BnuPZFAIPS97Zuhts96wIdJMiNIywT-m9JzQ0el8d_DgIBBu_DJ-Tq8im8SxSHmAGkzLctWEg5FH7cP-vj0?purpose=inline)

**Docker Architecture – Deep Dive**

-   Docker Client

-   Docker Daemon

-   REST API

-   Docker Registry

-   Container Runtime

-   Complete Docker command execution flow

**Important:** We will install and configure Docker Engine on Ubuntu 24.04 on Day 3.

Your first task is to execute the Ubuntu system-check commands and understand the Docker fundamentals.
