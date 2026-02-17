# Module 8 - Build Automation & CI/CD with Jenkins

This repository contains a demo project created as part of my **DevOps studies** in the **TechWorld with Nana – DevOps Bootcamp**.

https://www.techworld-with-nana.com/devops-bootcamp

***Demo Project:*** Install Jenkins on DigitalOcean

***Technologies used:*** Jenkins, Docker, DigitalOcean, Linux

***Project Description:*** 

- Create an Ubuntu server on DigitalOcean
- Set up and run Jenkins as Docker container
- Initialize Jenkins

---

## Setup Steps

### 1. Create a Droplet

Provision a new Ubuntu droplet on DigitalOcean with the following specs:

| Setting | Value |
|--------|-------|
| OS | Ubuntu (latest LTS) |
| RAM | 4 GB |
| CPUs | 2 |

![Droplet Configuration](./images/droplet.png)

---

### 2. Configure Firewall Rules

Open the required ports to allow external access to Jenkins:

| Port | Protocol | Purpose |
|------|----------|---------|
| `8080` | TCP | Jenkins Web UI |
| `50000` | TCP | Jenkins agent communication |

> **Tip:** Restrict access to trusted IP addresses where possible to improve security.

---

### 3. Install Docker

SSH into the droplet and install Docker:

```sh
ssh root@<DROPLET_IP>
apt update && apt install -y docker.io
```

> Replace `<DROPLET_IP>` with the public IP address of your droplet.

---

### 4. Run Jenkins as a Docker Container

Start the Jenkins container with persistent storage:

```sh
docker run \
  -p 8080:8080 \
  -p 50000:50000 \
  -d \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts
```

| Flag | Description |
|------|-------------|
| `-p 8080:8080` | Expose the Jenkins Web UI |
| `-p 50000:50000` | Expose the agent communication port |
| `-d` | Run container in detached mode |
| `-v jenkins_home:/var/jenkins_home` | Mount a named volume for data persistence |

---

### 5. Initialize Jenkins

#### Retrieve the Initial Admin Password

**Option A — via the container shell:**

```sh
docker exec -it <container_id> bash
cat /var/jenkins_home/secrets/initialAdminPassword
```

**Option B — via the Docker volume on the host:**

```sh
# Find the volume mount point
docker volume inspect jenkins_home

# Read the password directly (using the MountPoint from the output above)
cat /var/lib/docker/volumes/jenkins_home/_data/secrets/initialAdminPassword
```

> Copy the password and paste it into the Jenkins setup wizard at `http://<DROPLET_IP>:8080`.

![Jenkins Initialization](./images/jenkins-init.gif)
