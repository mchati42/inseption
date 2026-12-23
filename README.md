*This project has been created as part of the 42 curriculum by mchati.*

# Inception

## Description

**Inception** is a 42 system administration project: build and orchestrate a small web infrastructure with **Docker Compose**, running inside a virtual machine.

The goal is to virtualize several services as separate Docker containers, each built from its own Dockerfile (based on the penultimate stable version of Alpine or Debian), connected through a dedicated Docker network:

- **NGINX** — the only entry point, serving over port **443** with **TLSv1.2 / TLSv1.3**
- **WordPress + php-fpm** — the website, without nginx
- **MariaDB** — the database, without nginx
- **Named volumes** — one for the WordPress database and one for the WordPress website files, persisted on the host under `/home/mchati/data`
- **Docker network** — connects the containers internally
- **Secrets / `.env`** — no credentials stored in Dockerfiles or tracked in Git

Each service uses its own Dockerfile. Containers are configured to restart automatically on crash, and no forbidden shortcuts (`network: host`, `links`, `tail -f`, `sleep infinity`, etc.) should be used.

### Project status

> 🚧 **In progress.** This repository currently contains only the project subject (`subject.md`). The `srcs/` directory, Dockerfiles, `docker-compose.yml`, Makefile, secrets, and documentation files (`USER_DOC.md`, `DEV_DOC.md`) will be added as the infrastructure is built.

### Required repository structure

```text
inception/
├── Makefile
├── secrets/
│   ├── credentials.txt
│   ├── db_password.txt
│   └── db_root_password.txt
└── srcs/
    ├── .env
    ├── docker-compose.yml
    └── requirements/
        ├── mariadb/
        │   ├── Dockerfile
        │   ├── conf/
        │   └── tools/
        ├── nginx/
        │   ├── Dockerfile
        │   ├── conf/
        │   └── tools/
        └── wordpress/
            ├── Dockerfile
            ├── conf/
            └── tools/
```

### Design choices and comparisons

**Docker vs Virtual Machines**
Docker containers share the host kernel and isolate only the user space, so they are lightweight, start quickly, and use fewer resources than VMs. A virtual machine emulates full hardware and runs a complete guest OS, offering stronger isolation but much more overhead. Inception runs multiple Docker containers inside a single virtual machine.

**Secrets vs Environment Variables**
Environment variables (`.env`) are easy to use for non-sensitive configuration such as `DOMAIN_NAME`, but they can leak through logs, `docker inspect`, or a process environment dump. Docker secrets mount sensitive values as files under `/run/secrets/` inside the container and are not exposed in the image history. Inception keeps confidential values out of Git and prefers Docker secrets for passwords.

**Docker Network vs Host Network**
With the default Docker bridge network, each container gets its own isolated network namespace and communicates with others through an explicit user-defined network. Host networking (`network: host`) shares the host's network stack, removing isolation and allowing any container to bind any host port — which is forbidden and unsafe for this project. Inception uses a dedicated user-defined network so only NGINX is exposed on port 443.

**Docker Volumes vs Bind Mounts**
Named volumes are managed by Docker (stored under its own data directory), are portable, and can be backed up or managed with Docker commands. Bind mounts directly map a host path into a container, which depends on the host filesystem and is explicitly disallowed for the two required storage volumes in this project. Inception uses named volumes, configured so their data is accessible on the host in `/home/mchati/data`.

## Instructions

The Makefile will build the images with `docker compose up -d --build` and stop the stack with `docker compose down`. Prerequisites on the virtual machine:

- Docker Engine and the Docker Compose plugin
- A local domain entry: add `127.0.0.1 mchati.42.fr` to `/etc/hosts`
- Available ports: `443` (NGINX)

Once the infrastructure is implemented, the expected workflow will be:

```bash
make          # build and start all services
make down     # stop all services
```

The website will be reachable at `https://mchati.42.fr` and the WordPress admin panel at the configured admin path.

Additional required documentation:

- `USER_DOC.md` — user and administrator guide (start/stop, access, credentials, health checks)
- `DEV_DOC.md` — developer guide (environment setup, build, container and volume management, data persistence)

## Resources

- [Docker documentation](https://docs.docker.com/)
- [Docker Compose documentation](https://docs.docker.com/compose/)
- [NGINX documentation](https://nginx.org/en/docs/)
- [WordPress documentation](https://wordpress.org/documentation/)
- [MariaDB documentation](https://mariadb.org/documentation/)
- [PID 1 and Docker best practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
- 42 Inception subject — [`subject.md`](./subject.md)

## AI Usage

AI was used to help organize and format this README from the project subject (structure, summaries of requirements, and comparison sections). No implementation code has been generated by AI; all infrastructure files will be written, reviewed, and understood by the author.
