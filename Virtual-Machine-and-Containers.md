### Container VS Virtual Machine
* Containers virtualize at the operating system level, hosts multiple containers under one OS. It share the host OS kernel but run isolated user-space.
* VMs runs on top of hypervisor and virtualize the hardware. Each VM runs a full guest operating system including its own kernel.

<img width="800" height="350" alt="DOCKER COMPONENTS" src=https://github.com/user-attachments/assets/3e38a398-5ac3-44c8-a97a-fb978f0cd2af/>

### Docker
* **Docker** is a platform that allows you to automate the deployment, scaling, and management of applications in **lightweight containers**. A **container** is a package that includes an application and all its dependencies, ensuring that it can run consistently across different environments.
￼
<img width="700" height="450" alt="DOCKER COMPONENTS" src="https://github.com/user-attachments/assets/93bc0969-4edc-4ba4-9909-f3ffa6a1e5f0" />

**Docker has 3 components**
* **Client-Docker** runs in a client-server architecture that means docker client can connect to the docker host locally or remotely. Docker client is way to interact with docker host (Deamon). Docker client uses Docker APIs to interact with host.
    * docker build, docker run, docker push (pushes image to registry)
    * docker ps – list all containers
    * docker version, info, images, stop start, restart, rmi (remove), volume
    * docker-compose up, down, build, ps, logs
* **Docker Host** provide complete environment to run your application, that include **Deamon**, containers and images.
Docker Daemon- Manages the images, listens to docker APIs. Takes command 
“??by CLI or REST API 
   * **Images** are read-only binary files, used for building containers. You specify the steps in docker file and build it to create the image.	
   * **Container** is a runnable instance of an image. You can create, start, stop and delete a container using Docker API or CLI.
      
<img width="600" height="300" alt="AD_4nXf_efSdLp8UDsrQGFYurs0Xrr_5GvaKtDu0ODktlHClnkjwrlKQUOO9duV5licrwcMHVyciw1_H-RHhOkRzHUyDnkEY1gZYbOXdrYRf9cQMIarj_qpfNubw" src="https://github.com/user-attachments/assets/c98e6213-9d1b-457c-b268-f4b454d7c986" />
	
   
* **Registry** is the services where you store and download images. It is a repository that hosts one or images.

### Docker VS Kubernates
* **Docker** is a platform to build, package, and run containers. 
* Kubernetes is a platform to **orchestrate and manage containers at scale**.

* **For container orchestration- we can use _Docker Swarm_ or _Kubernetes_,  both are container orchestration platforms**. Kubernetes is preferred tool, as is more feature-rich and scalable, while Docker Swarm is simpler but limited in features.

**Capability** | **Docker (Standalone)** | **Kubernetes**
-- | -- | --
**Multi-host container orchestration** | Needs manual setup or **Docker Swarm** | ✅ Built-in orchestration across many nodes
**Automated scaling** | Manual scaling via CLI (docker run / docker-compose scale) | ✅ Horizontal Pod Autoscaler (scales up/down based on CPU/memory or custom metrics)


