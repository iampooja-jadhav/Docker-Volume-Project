# Docker Volumes Project (Bind, Named & Anonymous Volumes)

## Project Description

This project demonstrates the practical implementation of Docker Volumes to understand how data persistence works in Docker containers. It covers all three types of volumes:

- Bind Volume

- Named Volume

- Anonymous Volume

The project uses the Nginx container to show how data is stored and shared between the host system and containers.

## Objective

- Understand different types of Docker volumes

- Learn how data persists even after container deletion

- Perform hands-on practice with real Docker commands

## Architecture
    User (Browser)
    |
    v
    Docker Container (Nginx)
    |
    v
    Docker Volume
    ├── Bind Mount
    ├── Named Volume
    └── Anonymous Volume
![](./Img/Architecture.png)

## Launch A EC2 Instance:
![](./Img/Instance.png)

## Docker Volume Types
### 1. Bind Volume

A Bind Volume maps a specific directory from the host machine to a directory inside the container.

Command
  
    docker run -d -p 80:80 --name nginx_bind \ -v /home/ec2-user/app:/usr/share/nginx/html nginx

![](./Img/bind%20run.png)

### Key Points:

- Direct connection between host and container

- Data changes reflect immediately on both sides

- Mostly used in development environments

###  2. Named Volume

A Named Volume is managed by Docker and identified by a custom name.

command:

    docker volume create my_volume
    docker run -d -p 80:80 --name nginx_named \-v my_volume:/usr/share/nginx/html nginx

![](./Img/Name%20runn.png)

### Key Points:

- Docker manages the storage location

- Easy to reuse and backup

- Best suited for production environments

### 3. Anonymous Volume

An Anonymous Volume is created automatically by Docker without a specific name.

command:

    docker run -d -p 8081:80 --name nginx_anon \
    -v /usr/share/nginx/html nginx

![](./Img/Anonomous%20run.png)

### Key Points:

- No user-defined name

- Mostly used for temporary data

- Removed automatically if not referenced

## Docker Volume Types Comparison

| Feature            | Bind Volume              | Named Volume             | Anonymous Volume          |
|--------------------|--------------------------|--------------------------|---------------------------|
| Managed By         | User (Host System)       | Docker                   | Docker                    |
| Has Name           | No                       | Yes                      | No                        |
| Data Persistence   | Yes                      | Yes                      | Temporary                 |
| Host Dependency    | High                     | Low                      | None                      |
| Use Case           | Development              | Production               | Testing / Temporary Use   |


## Useful Docker Commands
#### List Volumes
     
       docker volume ls

#### Inspect Volume

      docker volume inspect my_named_volume

#### Remove Volumes

    docker volume rm my_named_volume
## Outputs:
### 1. Bind Volume

![](./Img/Bind%20Output.png)

### 2. Name Volume

![](./Img/Name%20output.png)

### 3. Anonymous Volume

![](./Img/anonymous%20Ootput.png)


## Key Learnings

- Bind volumes depend on host paths

- Named volumes are Docker-managed and reusable

- Anonymous volumes are temporary

- Data persists even after container removal (Bind & Named)

## Conclusion

This Docker Volume project provides a clear hands-on understanding of data persistence in Docker. Through practical implementation, it demonstrates how containers can store and manage data effectively using different volume types.

## Author

Pooja Jadhav

Github: https://github.com/iampooja-jadhav

Medium: https://medium.com/@jadhavpooja87970