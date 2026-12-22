# **Day 5 – Essential Docker Commands**

30-Day Docker Course

Beginner Level

**Environment:** Ubuntu 24.04
**Prerequisite:** Docker installed and running (Day 3).

## **Today's learning objectives**

By the end of Day 5, you will understand:

1.  Essential Docker commands.

2.  Image management commands.

3.  Container management commands.

4.  Container lifecycle.

5.  Docker filtering and formatting.

6.  Docker logs and troubleshooting.

7.  Real-time DevOps command execution.

## **1\. Docker command structure**

Most Docker commands follow this structure:

```
docker [OPTIONS] COMMAND
```

Examples:

```
sudo docker ps
sudo docker images
sudo docker pull nginx
sudo docker run -d nginx
```

Explanation:

| Command | Purpose |
| --- | --- |
| `docker ps` | List containers |
| `docker images` | List images |
| `docker pull` | Download image |
| `docker run` | Create and start container |
| `docker stop` | Stop container |
| `docker rm` | Remove container |

## **2\. Docker version and system information**

### **2.1 Check Docker version**

```
sudo docker --version
```

Displays the installed Docker CLI version.

### **2.2 Display detailed version information**

```
sudo docker version
```

Shows both Docker Client and Server information.

### **2.3 Display Docker system information**

```
sudo docker info
```

Important information includes:

-   Number of containers.

-   Number of images.

-   Storage driver.

-   Docker root directory.

-   Operating system.

-   Server version.

-   Available resources.

### **2.4 Check Docker service**

```
sudo systemctl status docker
```

Start Docker:

```
sudo systemctl start docker
```

Restart Docker:

```
sudo systemctl restart docker
```

Enable Docker during system startup:

```
sudo systemctl enable docker
```

## **3\. Docker Image Management Commands**

A Docker image is a template used to create containers.

### **3.1 Download an image**

```
sudo docker pull nginx
```

Download a specific version:

```
sudo docker pull nginx:latest
```

Download Ubuntu:

```
sudo docker pull ubuntu:24.04
```

### **3.2 List images**

```
sudo docker images
```

Alternative:

```
sudo docker image ls
```

### **3.3 List all image records**

```
sudo docker image ls -a
```

### **3.4 Inspect an image**

```
sudo docker image inspect nginx
```

Displays detailed image metadata and configuration.

### **3.5 View image history**

```
sudo docker history nginx
```

Displays the image's layer history.

### **3.6 Tag an image**

A tag gives an image another repository name or version label.

```
sudo docker tag nginx:latest my-nginx:v1
```

Verify:

```
sudo docker images
```

You should see both `nginx:latest` and `my-nginx:v1`. They can reference the same image ID.

### **3.7 Remove an image**

```
sudo docker rmi my-nginx:v1
```

Remove Ubuntu image:

```
sudo docker rmi ubuntu:24.04
```

If a container still references the image, remove the container first where appropriate.

### **3.8 Remove unused images**

```
sudo docker image prune
```

Remove all images not used by existing containers:

```
sudo docker image prune -a
```

Be careful with `-a`: it can remove images you may want to reuse later.

## **4\. Docker Container Management Commands**

### **4.1 Create a container without starting it**

```
sudo docker create --name my-nginx nginx
```

Check:

```
sudo docker ps -a
```

The container is created but not running.

### **4.2 Start the container**

```
sudo docker start my-nginx
```

### **4.3 Run a new container**

```
sudo docker run -d --name web-app -p 8080:80 nginx
```

### **4.4 List running containers**

```
sudo docker ps
```

### **4.5 List all containers**

```
sudo docker ps -a
```

### **4.6 Stop a container**

```
sudo docker stop web-app
```

### **4.7 Restart a container**

```
sudo docker restart web-app
```

### **4.8 Pause a container**

```
sudo docker pause web-app
```

Pausing suspends the container's processes.

### **4.9 Unpause a container**

```
sudo docker unpause web-app
```

### **4.10 Kill a container**

```
sudo docker kill web-app
```

This sends a forceful termination signal to the container's main process.

**Difference between stop and kill:**

-   `docker stop`: normally sends SIGTERM, waits for the grace period, then sends SIGKILL if needed.

-   `docker kill`: sends SIGKILL by default.

### **4.11 Remove a container**

```
sudo docker rm web-app
```

Force remove:

```
sudo docker rm -f web-app
```

## **5\. Docker Container Lifecycle**

Understanding container lifecycle is very important for DevOps engineers.

**Docker Image**

Example: nginx

**Created**

docker create

**Running**

docker start / docker run

**Paused**

docker pause

**Stopped**

docker stop

**Removed**

docker rm

Example commands:

```
sudo docker create --name test-nginx nginx
sudo docker start test-nginx
sudo docker pause test-nginx
sudo docker unpause test-nginx
sudo docker stop test-nginx
sudo docker start test-nginx
sudo docker rm -f test-nginx
```

Note: A container can also exit on its own when its main process finishes or crashes.

## **6\. Docker Logs Commands**

In production environments, logs are essential for troubleshooting.

### **6.1 Display logs**

```
sudo docker logs web-app
```

### **6.2 Follow logs continuously**

```
sudo docker logs -f web-app
```

### **6.3 Display the latest 50 lines**

```
sudo docker logs --tail 50 web-app
```

### **6.4 Display timestamps**

```
sudo docker logs -t web-app
```

### **6.5 Display logs from the last 10 minutes**

```
sudo docker logs --since 10m web-app
```

**Real-time NOC/DevOps scenario:**

A user reports that the Department Management application is unavailable.

First check:

```
sudo docker ps -a
```

Then inspect logs:

```
sudo docker logs --tail 100 department-web
```

Check whether the container exited, whether the application reports errors, and whether its expected port is available.

## **7\. Docker Inspect and Execute Commands**

### **7.1 Inspect container**

```
sudo docker inspect web-app
```

### **7.2 Check container IP address**

```
sudo docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web-app
```

### **7.3 Check container status**

```
sudo docker inspect -f '{{.State.Status}}' web-app
```

### **7.4 Check container restart count**

```
sudo docker inspect -f '{{.RestartCount}}' web-app
```

### **7.5 Execute commands inside a container**

```
sudo docker exec -it web-app bash
```

If Bash is unavailable:

```
sudo docker exec -it web-app sh
```

### **7.6 Execute a single command**

```
sudo docker exec web-app hostname
```

### **7.7 Copy a file from host to container**

```
sudo docker cp index.html web-app:/usr/share/nginx/html/index.html
```

### **7.8 Copy a file from container to host**

```
sudo docker cp web-app:/etc/os-release ./os-release
```

## **8\. Docker Resource Monitoring Commands**

### **8.1 Check running container resource usage**

```
sudo docker stats
```

Displays live CPU, memory, network and block I/O information.

### **8.2 Display container processes**

```
sudo docker top web-app
```

### **8.3 Check Docker disk usage**

```
sudo docker system df
```

### **8.4 Display Docker disk usage in detail**

```
sudo docker system df -v
```

### **8.5 Display container resource information**

```
sudo docker inspect web-app
```

## **9\. Docker Filtering and Formatting**

These commands are useful when managing many containers in production.

### **9.1 Display only running container IDs**

```
sudo docker ps -q
```

### **9.2 Display all container IDs**

```
sudo docker ps -aq
```

### **9.3 Filter running containers**

```
sudo docker ps --filter status=running
```

### **9.4 Filter stopped containers**

```
sudo docker ps --filter status=exited
```

### **9.5 Filter by container name**

```
sudo docker ps -a --filter name=nginx
```

### **9.6 Display only container names**

```
sudo docker ps --format '{{.Names}}'
```

### **9.7 Display names and statuses**

```
sudo docker ps --format 'table {{.Names}}\t{{.Status}}'
```

### **9.8 Display image names**

```
sudo docker ps --format '{{.Image}}'
```

## **10\. Real-Time Practical Project – Department Web Server**

Let's create a simple Nginx-based Department Management web server.

[Exploring Microsoft Radius Application Platform - The New Stack](https://images.openai.com/static-rsc-4/TVh8NxOjrWasvQG3Ae95i_dL5bEu1nzCiftb6WYyr_LjVr4xiLzAtNVMkOMzC6ltoVuIbgWdRjISZ7WqIkfxo7zjjKHoeRP3LtK6wQOdnmlLpvhqERsg61q_SmMtQ8oMgSVNPldOcUffitxZS8h-BHqaUXWQmQKL24qPYpJdOz0?purpose=inline)

[thenewstack.io](https://thenewstack.io/exploring-microsoft-radius-application-platform/?utm_source=chatgpt.com)

### **Step 1: Download image**

```
sudo docker pull nginx
```

### **Step 2: Create container**

```
sudo docker run -d \
--name department-web \
-p 8080:80 \
nginx
```

### **Step 3: Verify**

```
sudo docker ps
```

### **Step 4: Access application**

Open:

```plaintext
http://localhost:8080
```

### **Step 5: Create an HTML page on Ubuntu**

```
mkdir -p ~/department-project

cd ~/department-project

nano index.html
```

Paste this content:

```
<!DOCTYPE html>
<html>
<head>
    <title>Department Management</title>
</head>
<body>
    <h1>Department Management Application</h1>
    <p>Docker deployment successful!</p>
</body>
</html>
```

Save with `Ctrl + O`, Enter, then `Ctrl + X`.

### **Step 6: Copy HTML into the container**

```
sudo docker cp index.html \
department-web:/usr/share/nginx/html/index.html
```

### **Step 7: Test**

Open:

```plaintext
http://localhost:8080
```

You should see your Department Management page.

### **Step 8: Verify logs**

```
sudo docker logs department-web
```

### **Step 9: Check resource utilization**

```
sudo docker stats department-web
```

Press `Ctrl + C` to exit the live stats view.

### **Step 10: Clean up**

```
sudo docker stop department-web
sudo docker rm department-web
```

Your Nginx image remains available locally.

## **11\. Common Docker Errors and Solutions**

| Error | Reason | Resolution |
| --- | --- | --- |
| Container name already in use | Existing container has same name | Rename or remove existing container |
| Port already allocated | Host port is occupied | Use another host port |
| No such container | Incorrect container name | Check `docker ps -a` |
| No such image | Image not downloaded | Use `docker pull` |
| Container is not running | Container stopped or exited | Check `docker ps -a` and logs |
| Permission denied | Insufficient Docker permissions | Use `sudo` or configure group access |

Useful troubleshooting sequence:

```
sudo systemctl status docker
sudo docker ps -a
sudo docker images
sudo docker logs container_name
sudo docker inspect container_name
sudo docker stats
```

## **12\. Day 5 Practical Exercises**

Try these exercises yourself before checking the solutions.

1.  Check Docker version.

2.  Check Docker system information.

3.  Download Nginx.

4.  Download Ubuntu 24.04.

5.  Tag Nginx as `my-nginx:v1`.

6.  Create a container named `test-web`.

7.  Start the container.

8.  Stop the container.

9.  Restart the container.

10.  Pause and unpause the container.

11.  Check container logs.

12.  Execute `hostname` inside the container.

13.  Display the container IP address.

14.  Display container resource utilization.

15.  Display only running container IDs.

16.  Display all container names.

17.  Copy an HTML file into a container.

18.  Check Docker disk usage.

19.  Remove the container.

20.  Remove the unused custom image tag.

### **Selected solutions**

```
sudo docker --version

sudo docker info

sudo docker pull nginx

sudo docker pull ubuntu:24.04

sudo docker tag nginx:latest my-nginx:v1

sudo docker create --name test-web nginx

sudo docker start test-web

sudo docker stop test-web

sudo docker restart test-web

sudo docker pause test-web

sudo docker unpause test-web

sudo docker logs test-web

sudo docker exec test-web hostname

sudo docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' test-web

sudo docker stats test-web

sudo docker ps -q

sudo docker ps --format '{{.Names}}'

sudo docker system df

sudo docker stop test-web

sudo docker rm test-web

sudo docker rmi my-nginx:v1
```

## **13\. Top 20 Docker Interview Questions and Answers**

**1\. What is Docker?**

Docker is a containerization platform used to package and run applications in isolated environments.

**2\. What is the difference between** `docker run` **and** `docker start`**?**

`docker run` creates and starts a new container. `docker start` starts an existing stopped container.

**3\. What is the difference between** `docker stop` **and** `docker kill`**?**

`stop` allows graceful termination first. `kill` sends SIGKILL by default.

**4\. What is** `docker ps -a`**?**

It displays all containers, including stopped containers.

**5\. What is** `docker exec`**?**

It executes a command inside a running container.

**6\. What is** `docker inspect`**?**

It provides detailed information about a Docker object.

**7\. What is** `docker logs`**?**

It displays the output produced by a container.

**8\. What is** `docker stats`**?**

It displays live container resource utilization.

**9\. What is** `docker top`**?**

It displays processes running inside a container.

**10\. What is** `docker cp`**?**

It copies files between the host and a container.

**11\. What is** `docker tag`**?**

It assigns another repository name or tag to an image.

**12\. What is** `docker image prune`**?**

It removes unused dangling images by default.

**13\. What is** `docker system df`**?**

It displays Docker disk usage.

**14\. What is** `docker pause`**?**

It suspends the processes in a running container.

**15\. What is** `docker unpause`**?**

It resumes a paused container.

**16\. What is** `docker create`**?**

It creates a container without starting it.

**17\. How do you check a container's IP address?**

Use `docker inspect` and read the network settings.

**18\. How do you check why a container stopped?**

Use `docker ps -a`, `docker logs` and `docker inspect`.

**19\. How do you see only running container IDs?**

```
sudo docker ps -q
```

**20\. How do you check Docker service status?**

```
sudo systemctl status docker
```

## **14\. Day 5 Homework Checklist**

**Practical progress**

## **0****/10**

Checked Docker version and system information

Practised image pull, tag and inspect

Practised create, start, stop and restart

Practised pause and unpause

Used Docker logs and exec

Used Docker cp

Checked Docker stats and disk usage

Practised container filtering and formatting

Completed Department Web Server project

Reviewed 20 interview questions

## **Day 6 Preview – Docker Image Layers**

Tomorrow we will learn:

-   What are Docker image layers?

-   How Docker creates image layers.

-   Read-only and writable layers.

-   Copy-on-Write (CoW).

-   Image caching.

-   How Docker reduces image build time.

-   Image layer troubleshooting.

-   Real-time Docker image layer practicals.

**Your next step:** Complete the Department Web Server project and share your `sudo docker ps -a` output if you want me to check your practical work.
