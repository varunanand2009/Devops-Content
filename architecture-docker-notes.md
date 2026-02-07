# Application Architecture & Docker -- Complete Notes

## 1. Application Architecture Overview

Applications can follow different architectural patterns such as:

-   **1-Tier Architecture**
-   **2-Tier Architecture**
-   **3-Tier Architecture**

In real-world enterprise environments, **most applications follow a
Three-Tier Architecture**.

------------------------------------------------------------------------

# 2. Three-Tier Architecture

A typical three-tier application consists of:

## 2.1 Frontend Layer (Presentation Layer)

This is the **user interface** that users interact with.

**Example:**\
When we open Netflix, the UI we see is the **frontend**.

**Technologies used:**

-   HTML\
-   CSS\
-   JavaScript\
-   ReactJS / Angular / Vue

**Developers:**\
Frontend Developers (also called **UI/UX Engineers**)

------------------------------------------------------------------------

## 2.2 Backend Layer (Application Layer)

This is the **core logic** of the application.

It usually contains **three internal components**:

### 1. Web Components

-   Receive user requests (HTTP/HTTPS)
-   Communicate with application services\
-   Example: **Nginx, Apache, Tomcat**

### 2. Business Components

-   Contain **actual application logic / source code**
-   Handle processing, validation, and workflows

**Languages used:** - Java\
- Python\
- .NET\
- Node.js\
- PHP

### 3. Persistence Components

-   Responsible for **storing and retrieving data**
-   Communicate with the database layer

------------------------------------------------------------------------

## 2.3 Database Layer

Stores the **entire application data**.

**Handled by:** Database Engineers / DBAs

**Examples:**

-   MySQL\
-   PostgreSQL\
-   Oracle\
-   MongoDB

------------------------------------------------------------------------

# 3. Monolithic Architecture

In a **monolithic application**:

-   All features/modules exist in **one single codebase**
-   Deployed on **one server**
-   Connected to **one database**

### Problems

-   **Single Point of Failure**\
    If the server crashes → entire application goes down.

-   **Scaling difficulty**\
    Cannot scale individual features independently.

-   **Tight coupling**\
    Any small change requires **full redeployment**.

------------------------------------------------------------------------

# 4. Microservices Architecture

To overcome monolithic limitations, we use **Microservices
Architecture**.

### Key Idea

-   Each **feature/module** runs on a **separate service**
-   Each service can have:
    -   its **own server**
    -   its **own database**
-   Services communicate via:
    -   **REST APIs**
    -   **Message queues**
    -   **Service mesh**

### Advantages

-   Independent deployment\
-   Better scalability\
-   Fault isolation\
-   Faster development cycles

### Disadvantage

-   **Higher infrastructure & maintenance cost**
-   Increased **operational complexity**

------------------------------------------------------------------------

# 5. Containerization

To reduce infrastructure cost and improve portability, we use
**containers**.

## What is Containerization?

Containerization allows:

-   Packaging application + dependencies together\
-   Running consistently across:
    -   Developer environment\
    -   Testing environment\
    -   Production environment

------------------------------------------------------------------------

# 6. Why Docker is Needed

### Traditional Problem

Developers, testers, and production may use **different environments**:

  Environment   Java Version
  ------------- --------------
  Dev           Java 17
  Test          Java 21
  Stage         Java 24

This causes **"it works on my machine"** issues.

------------------------------------------------------------------------

## Docker Solution

Docker provides:

-   **Same runtime environment everywhere**
-   Fast deployment
-   Lightweight isolation
-   Version-controlled images

------------------------------------------------------------------------

# 7. Docker Basics

## 7.1 What is Docker?

Docker is a **containerization platform** that uses:

-   **OS-level virtualization**
-   **Linux kernel namespaces & cgroups**

> Note: Docker is **not exactly PaaS**.\
> It is a **container runtime/platform** used inside DevOps & cloud
> platforms.

------------------------------------------------------------------------

## 7.2 Docker Image

A **Docker Image** contains:

-   Base OS layer\
-   Required packages/libraries\
-   Application binaries\
-   Configuration

Images are **read-only templates** used to create containers.

------------------------------------------------------------------------

## 7.3 Docker Container

A **container** is:

-   A **running instance of a Docker image**
-   Lightweight and isolated
-   Shares host kernel but has separate:
    -   filesystem
    -   network
    -   processes

------------------------------------------------------------------------

# 8. Docker Architecture

## Docker Client

Where we run commands:

    docker build
    docker run
    docker pull

------------------------------------------------------------------------

## Docker Host

The machine where Docker is installed.

Contains:

-   **Docker Daemon (`dockerd`)**
-   Images
-   Containers
-   Networks
-   Volumes

------------------------------------------------------------------------

## Docker Registry (Docker Hub)

A repository for storing Docker images.

Examples:

-   **Docker Hub**
-   **AWS ECR**
-   **JFrog Artifactory**
-   **Nexus Registry**

------------------------------------------------------------------------

# 9. Docker Workflow

1.  Write a **Dockerfile**\
2.  Build a **Docker Image**
3.  Push image to **registry**
4.  Pull image on server
5.  Run **Docker Container**

------------------------------------------------------------------------

# 10. Practical Docker Commands

## List Docker Images

    docker images

------------------------------------------------------------------------

## List Running Containers

    docker ps

------------------------------------------------------------------------

## List All Containers (Running + Stopped)

    docker ps -a

------------------------------------------------------------------------

# 11. Key Interview Points (Important)

-   Most enterprise apps use **3-tier architecture**
-   **Monolithic → Microservices → Containers → Kubernetes** evolution
-   Docker ensures **environment consistency**
-   Docker image = **template**, container = **runtime**
-   Docker uses **OS-level virtualization**, not hypervisor VM

------------------------------------------------------------------------

# 12. Next Learning Steps

To move toward **DevOps / SRE roles**, learn:

-   Docker Compose\
-   Kubernetes\
-   CI/CD pipelines\
-   Container registries\
-   Infrastructure as Code (Terraform, Ansible)

------------------------------------------------------------------------

**End of Notes**
