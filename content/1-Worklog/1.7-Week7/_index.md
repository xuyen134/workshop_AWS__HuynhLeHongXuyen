---
title: "Week 7 Worklog"
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

- Learn about Docker and the process of packaging applications using Containers.
- Practice building Docker Images and deploying through a Dockerfile.
- Study the basic CI/CD workflow.

### Tasks to be carried out this week:

| Day | Task                                                                                      | Start Date | Completion Date | Reference Material                                                                             |
| --- | ----------------------------------------------------------------------------------------- | ---------- | --------------- | ---------------------------------------------------------------------------------------------- |
| 1   | - Studied Docker: what containers are, and the difference between Containers and VMs.     | 01/06/2026 | 02/06/2026      | <https://www.youtube.com/watch?v=mXRqgMr_97U&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=3> |
| 2   | - Installed Docker, wrote a Dockerfile, and built a Docker Image for a simple web app.   | 02/06/2026 | 03/06/2026      |                                                                                                |
| 3   | - Practiced running Containers from Images, managed Containers with Docker CLI.           | 03/06/2026 | 04/06/2026      |                                                                                                |
| 4   | - Studied basic CI/CD: concepts, benefits, and popular tools (GitHub Actions).            | 05/06/2026 | 06/06/2026      |                                                                                                |
| 5   | - Explored Amazon ECR (Elastic Container Registry) and how to push Images to ECR.        | 06/06/2026 | 07/06/2026      |                                                                                                |

### Week 7 Achievements:

- **Docker and Containers**:

  - A **Container** packages software along with all its dependencies (code, runtime, libraries, config) to ensure the application runs consistently across all environments.
  - Comparing **Containers vs Virtual Machines**:
    - VM: runs a full OS, heavy, slow to start (~minutes).
    - Container: shares the host OS kernel, lightweight, starts quickly (~seconds).
  - **Docker** is the most popular platform for building, shipping, and running containers.
  - Core Docker components:
    - **Dockerfile**: a script defining how to build an Image.
    - **Docker Image**: a template used to create Containers.
    - **Docker Container**: a running instance of an Image.
    - **Docker Hub / ECR**: a registry to store and share Images.

- **Building and Running Docker**:

  - Wrote a **Dockerfile** for a Python Flask application:
    ```dockerfile
    FROM python:3.11-slim
    WORKDIR /app
    COPY requirements.txt .
    RUN pip install -r requirements.txt
    COPY . .
    EXPOSE 5000
    CMD ["python", "app.py"]
    ```
  - Built the Image: `docker build -t my-flask-app:latest .`
  - Ran the Container: `docker run -d -p 5000:5000 my-flask-app:latest`
  - Checked running Containers: `docker ps`, viewed logs: `docker logs <container_id>`.

- **Basic CI/CD Research**:

  - **CI (Continuous Integration)**: automates the build and test process when code is pushed to the repository.
  - **CD (Continuous Delivery/Deployment)**: automates the deployment process to staging/production environments.
  - Explored **GitHub Actions**: how to write workflow files (`.github/workflows/`) to automatically build and push Docker Images.
  - Got familiar with **Amazon ECR**: created a repository, logged in using `aws ecr get-login-password`, and pushed an Image to ECR.
