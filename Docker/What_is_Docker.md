# what is docker ?

before we understand the docker let's start with the problem first 

Say you join a team that builds a to-do app. It has a Node.js backend, a React frontend, and a database. Before you can work on it, you need the right version of Node.js, the right database, and every library the app depends on.

Then the questions start. Is your Node.js the same version as your teammates’? As the CI server’s? As production’s? What happens to the other project on your laptop that needs an older Node.js? Each difference is a chance for the app to work on one machine and fail on another.

-> before docker developer was using vitural machine :
but  Virtual machines (VMs). Ship the entire computer: a full operating system with your app installed (VMware, VirtualBox, AWS EC2 instances).
so it create real isloation but 
each vm carries a full os which is gigaba bites insize , take minutes to boot have ram using so it is expensive

# this is where the docker comes
Docker is an open-source platform that packages an application and all its dependencies into a lightweight, standardized unit called a container.

Containers fix this issue 'its work on my machine' by packaging an app together with everything it needs to run, so it runs the same way on every machine that has Docker.

so docker ensures the software runs identically whether it’s on a developer's laptop, a test server, or a cloud cluster.

so the docker has the following characteristics

1. Portability: Runs anywhere in local machine, cloud, on‑prem servers.
2. Consistency: Same behavior in development, testing, and production.
3. Lightweight: No full OS per app; containers share the host kernel.
4. Scalability: Ideal for microservices and orchestrators like Kubernetes and Docker Swarm.
5. Efficiency: Starts in seconds, uses fewer system resources.

# The core concept in docker

1. Docker File
A Dockerfile is a text file that contains a set of instructions used to build a Docker image. It defines everything an application needs to run, including its base environment, dependencies, configuration, and startup command.

Easy explanation:
Think of a Dockerfile as a recipe for your application.

Just like a recipe tells you which ingredients to use and how to prepare a dish, a Dockerfile tells Docker:
- Which environment to use (Node.js, Python, etc.).
- Which dependencies to install.
- Which application files to include.
- Which command to execute when the container starts.

2. Docker Image
A Docker image is a lightweight, standalone, and immutable package that contains everything an application needs to run, including its application code, runtime environment, dependencies, libraries, and configuration.

or

A read-only template built from a Dockerfile. You can store and share images on registries like 

3. Docker Container
A Docker container is an isolated running instance of a Docker image that executes an application in its own environment

or

 The live, running instance of a Docker image. You can spin up multiple isolated containers from a single image, and each gets its own temporary writable layer while running.

Continer commands:
docker run -d --name todo-2 -p 8080:3000 todo-app -> run a container in detach mode with custom name and port binding
docker ps -> show running container
dokcer ps -a -> show all containers
docker start continer_name_here -> start a container
docker stop continer_name_here -> top a container
dokcer rm container_name_here -> remove a container

-> Docker Containers vs. Virtual Machines (VMs)
shares the host machine os kernel | runs a full seaparate guest os and kernel
lightweight in size | heavy
starts in seconds | takes minutes to boot an entire os

![virtual machine vs docker containers](./images/vm_vs_containers.png)

4. Docker Registry: 
 a service that stores images so anyone with access can pull them. Docker Hub (docker.io) is Docker’s public registry and the default one. If you don’t name a registry, Docker uses Docker Hub.
Other registries include GitHub Container Registry, Amazon ECR, Azure Container Registry, and Google Artifact Registry

The 4 commands
Command	What it does
______________________
docker tag	Gives an existing image another name. It copies nothing.
-------------------------------------------------------------------
docker push	Uploads the image to a registry
-------------------------------------------------------------------
docker pull	Downloads it
-------------------------------------------------------------------
docker login	Signs in to a private registry
-------------------------------------------------------------------


5. Repository: 
A repository is one named collection of images inside a registry, usually for one app. library/node holds Node.js images. A team’s mobywhale/todo-app would hold theirs.

6. Tag:
 Tag names one image inside a repository, usually a version or variant: 22, 22-slim, 1.0, latest. One image can carry several tags.

 Put together, those parts make an image’s full name:
------------------------------------------------------------------
Part |	In docker.io/library/node:22-slim	| If you leave it out
------------------------------------------------------------------
Registry |	docker.io	 | Docker uses Docker Hub                   
-----------------------------------------------------
Repository |	library/node |	Required
-------------------------------------------------------------------
Tag	| 22-slim |	Docker uses latest
------------------------------------------------------------------

The first part of a repository name is its namespace: a Docker Hub user or organization, such as mobywhale. Docker Official Images live in the special library namespace, which you can leave out too. That’s why node:22-slim and docker.io/library/node:22-slim are the same image.

7. Volume
Storage that lives outside the container (Your database data survives when the container is deleted)

commands:
-v  volume name : folder inside the container   for example : bookeasy-pgdata:/var/lib/postgresql/data
docker run -d -p 3000:3000 --name todo -v todo-data:/etc/todos todo-app

8. Network
A Docker network is a virtual network that connects Docker containers and allows them to communicate with each other.

or simply

Lets containers talk to each other by name

9. Port mapping
-p 3000:3000 connects your laptop's port to the container's port

10. Docker Compose
Docker Compose let you run an entire stack—such as a backend API, a PostgreSQL database, and a Redis cache—in separate, connected containers with a single command
YAML file that defines several containers together ("Start my whole system" with one command)

Imagine you're developing a full-stack application using:
- Next.js (Frontend)
- Node.js + Express (Backend)
- PostgreSQL (Database)
- Redis (Caching)
Normally, you would need to manage and start each container separately.

Docker Compose makes this easier. You define all these services in a single file called compose.yaml, and Docker Compose manages them together.3. The words in a Compose file
Word	Meaning	Same as this flag
services	The list of containers. Each one is a "service".	each docker run
image	Use a ready-made image	postgres:17
build	Build the image from a Dockerfile	docker build
ports	Laptop port : container port	-p
environment	Environment variables	-e
volumes	Attach a volume	-v
depends_on	Start this one after another	new
healthcheck	A test that tells Docker when the service is really ready	new

Two things Compose does for you:

It creates a network automatically, and every service joins it. So the service name is the hostname. A service called db is reached at @db, exactly like before, and you never run docker network create.
It creates the volumes you declare.
