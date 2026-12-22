# **Day 4 – Docker Images and Containers**

30-Day Docker Course

Beginner Level

**Today's goal:** Understand Docker images and containers in detail and learn how to create, run, inspect, manage, and remove them using Ubuntu 24.04 commands.

## **1\. What is a Docker Image?**

A Docker image is a read-only template used to create Docker containers.

It contains everything required to run an application:

-   Application code

-   Runtime environment

-   Libraries and dependencies

-   Configuration files

-   Required system packages

**Example:** The Nginx image contains the Nginx web server and the files needed to run it.

```
sudo docker pull nginx
```

This downloads the Nginx image from Docker Hub.

Check downloaded images:

```
sudo docker images
```

Example output:

```plaintext
REPOSITORY   TAG       IMAGE ID       CREATED        SIZE
nginx        latest    abc123456789   2 weeks ago    192MB
```

**Important:** An image is a template. It does not run an application by itself.

## **2\. What is a Docker Container?**

A container is a running or stopped instance of a Docker image.

For example:

-   Image: Nginx

-   Container: A running Nginx web server created from that image.

Create and run a container:

```
sudo docker run -d --name my-nginx -p 8080:80 nginx
```

Explanation:

| Option | Meaning |
| --- | --- |
| `docker run` | Create and start a container |
| `-d` | Run in background |
| `--name` | Assign container name |
| `-p 8080:80` | Map host port 8080 to container port 80 |
| `nginx` | Image name |

Open this URL in your browser:

```plaintext
http://localhost:8080
```

You should see the Nginx welcome page.

## **3\. Difference Between Docker Image and Container**

**Docker Image**

Read-only template containing application and dependencies

docker run

**Container 1**

Nginx instance

**Container 2**

Nginx instance

One image can create multiple containers.

| Docker Image | Docker Container |
| --- | --- |
| Template | Running/stopped instance |
| Read-only | Has a writable container layer |
| Created using Dockerfile/build | Created from an image |
| Stored locally or in registry | Managed by Docker Engine |
| Example: `nginx` | Example: `my-nginx` |

## **4\. Important Docker Image Commands**

### **4.1 Download an image**

```
sudo docker pull nginx
```

Downloads the Nginx image.

### **4.2 List images**

```
sudo docker images
```

Shows locally available images.

### **4.3 Inspect an image**

```
sudo docker inspect nginx
```

Displays detailed image configuration, metadata and other information.

### **4.4 View image history**

```
sudo docker history nginx
```

Shows the image's build history and layers.

### **4.5 Download Ubuntu image**

```
sudo docker pull ubuntu:24.04
```

Here:

-   `ubuntu` = image name

-   `24.04` = image tag

### **4.6 List all images**

```
sudo docker image ls -a
```

### **4.7 Remove an image**

```
sudo docker rmi nginx
```

Docker will not remove an image if a container still depends on it. Stop and remove dependent containers first, if appropriate.

## **5\. Important Docker Container Commands**

### **5.1 Create and start a container**

```
sudo docker run -d --name webserver nginx
```

### **5.2 List running containers**

```
sudo docker ps
```

### **5.3 List all containers**

```
sudo docker ps -a
```

Includes stopped containers.

### **5.4 Stop a container**

```
sudo docker stop webserver
```

### **5.5 Start a stopped container**

```
sudo docker start webserver
```

### **5.6 Restart a container**

```
sudo docker restart webserver
```

### **5.7 View container logs**

```
sudo docker logs webserver
```

Follow logs continuously:

```
sudo docker logs -f webserver
```

Press `Ctrl + C` to stop following logs.

### **5.8 Inspect a container**

```
sudo docker inspect webserver
```

### **5.9 Execute a command inside a running container**

```
sudo docker exec -it webserver bash
```

If Bash is unavailable in the image, try:

```
sudo docker exec -it webserver sh
```

Inside the container, execute:

```
hostname
whoami
ls
```

Exit:

```
exit
```

### **5.10 Remove a container**

```
sudo docker stop webserver
sudo docker rm webserver
```

Force removal is possible with:

```
sudo docker rm -f webserver
```

Use force removal carefully because it stops a running container.

## **6\. Difference Between** `docker run` **and** `docker start`

This is an important interview question.

**docker run**

Creates a new container from an image and starts it.

```
sudo docker run -d --name nginx-test nginx
```

**docker start**

Starts an existing stopped container.

```
sudo docker start nginx-test
```

Remember:

-   `run` = create + start

-   `start` = start existing container

## **7\. Interactive Mode vs Detached Mode**

### **Interactive mode**

```
sudo docker run -it ubuntu:24.04 bash
```

Explanation:

-   `-i` keeps standard input open.

-   `-t` allocates a terminal.

-   `bash` starts the Bash shell.

Inside the container:

```
cat /etc/os-release
pwd
ls
```

Exit:

```
exit
```

### **Detached mode**

```
sudo docker run -d --name nginx-background nginx
```

The container runs in the background.

Check:

```
sudo docker ps
```

**Real-time DevOps usage:**

| Mode | Typical usage |
| --- | --- |
| Interactive | Debugging, testing commands, Linux practice |
| Detached | Web servers, APIs, databases, application services |

## **8\. Hands-on Practical Project – Nginx Web Server**

Let's deploy an Nginx container.

**Step 1: Download image**

```
sudo docker pull nginx
```

**Step 2: Create container**

```
sudo docker run -d \
--name department-web \
-p 8080:80 \
nginx
```

**Step 3: Verify container**

```
sudo docker ps
```

**Step 4: Test application**

```plaintext
http://localhost:8080
```

**Step 5: Check logs**

```
sudo docker logs department-web
```

**Step 6: Enter container**

```
sudo docker exec -it department-web bash
```

Inside:

```
ls /usr/share/nginx/html
cat /usr/share/nginx/html/index.html
```

Exit:

```
exit
```

**Step 7: Stop and restart**

```
sudo docker stop department-web
sudo docker start department-web
```

**Step 8: Clean up**

```
sudo docker stop department-web
sudo docker rm department-web
```

## **9\. Real-Time DevOps Scenario**

Imagine your organization has a Department Management application.

Your team needs two application instances for testing.

**Nginx Docker Image**

One reusable image

**Container 1**

Port 8081

Department Test 1

**Container 2**

Port 8082

Department Test 2

Run:

```
sudo docker run -d \
--name department-test-1 \
-p 8081:80 nginx

sudo docker run -d \
--name department-test-2 \
-p 8082:80 nginx
```

Verify:

```
sudo docker ps
```

Test in your browser:

```plaintext
http://localhost:8081
http://localhost:8082
```

Both containers use the same image but have different names and host ports.

## **10\. Troubleshooting Common Issues**

| Problem | Possible reason | Solution |
| --- | --- | --- |
| Container exits immediately | Main process stopped | Check `docker logs` |
| Container name already exists | Name is already used | Use another name or remove old container |
| Port already allocated | Host port is occupied | Choose another host port |
| Image not found | Wrong image/tag | Check image name and tag |
| Cannot remove image | Container depends on it | Remove dependent container first |
| Permission denied | User lacks Docker access | Use `sudo` or configure Docker group securely |

Useful troubleshooting commands:

```
sudo docker ps -a
sudo docker images
sudo docker logs container_name
sudo docker inspect container_name
sudo docker system df
```

## **11\. Day 4 Exercises**

Try these practical tasks on Ubuntu 24.04.

1.  Download the Nginx image.

2.  Download Ubuntu 24.04 image.

3.  Display all downloaded images.

4.  Create a container named `my-web`.

5.  Map host port `8085` to container port `80`.

6.  Check running containers.

7.  Stop `my-web`.

8.  Start `my-web` again.

9.  Check container logs.

10.  Enter the container using `docker exec`.

11.  Inspect the container.

12.  Remove the container.

13.  Display all containers, including stopped ones.

14.  Check the image history of Nginx.

15.  Create two containers from the same Nginx image.

**Solutions for selected exercises**

```
sudo docker pull nginx
sudo docker pull ubuntu:24.04

sudo docker images

sudo docker run -d \
--name my-web \
-p 8085:80 nginx

sudo docker ps
sudo docker stop my-web
sudo docker start my-web
sudo docker logs my-web
sudo docker exec -it my-web bash
sudo docker inspect my-web
sudo docker stop my-web
sudo docker rm my-web
sudo docker ps -a
sudo docker history nginx
```

## **12\. Top 20 Docker Interview Questions and Answers**

**1\. What is a Docker image?**

A Docker image is a read-only template used to create containers.

**2\. What is a Docker container?**

A container is an instance of a Docker image.

**3\. Can multiple containers use the same image?**

Yes. Multiple containers can be created from one image.

**4\. What is the difference between an image and a container?**

An image is a template; a container is an instance created from it.

**5\. What is** `docker pull`**?**

It downloads an image from a registry.

**6\. What is** `docker run`**?**

It creates and starts a new container.

**7\. What is** `docker start`**?**

It starts an existing stopped container.

**8\. What is** `docker ps`**?**

It lists running containers.

**9\. What is** `docker ps -a`**?**

It lists all containers, including stopped containers.

**10\. What is** `docker images`**?**

It lists locally available Docker images.

**11\. What is** `docker rmi`**?**

It removes a Docker image.

**12\. What is** `docker rm`**?**

It removes a container.

**13\. What is detached mode?**

It runs a container in the background using `-d`.

**14\. What is interactive mode?**

It provides an interactive terminal using `-it`.

**15\. What is port mapping?**

It connects a host port to a container port using `-p`.

**16\. What is** `docker exec`**?**

It executes a command inside an existing running container.

**17\. What is** `docker logs`**?**

It displays output generated by a container.

**18\. What is** `docker inspect`**?**

It displays detailed configuration and metadata of Docker objects.

**19\. What happens when you stop a container?**

The main process is stopped, but the container remains available to restart.

**20\. Can we delete an image while a container is using it?**

Normally, Docker prevents removing an image that is referenced by existing containers.

## **13\. Day 4 Homework Checklist**

**Your practical progress**

## **0****/****10**

Downloaded Nginx image

Downloaded Ubuntu 24.04 image

Created an Nginx container

Mapped host port 8085 to container port 80

Executed commands inside a container

Checked container logs

Inspected a container

Stopped and restarted a container

Removed a container

Created two containers from one image

**Day 5 Preview:** Essential Docker Commands – practical command usage, container lifecycle, image management, filtering, formatting and troubleshooting.

When you finish today's practicals, share your `sudo docker ps -a` and `sudo docker images` output, and we can verify your setup before Day 5.
