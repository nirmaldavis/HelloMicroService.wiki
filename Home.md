# Sample Micro Service with Docker

A Sample Micro Service build with Express  framework on Node JS build on base ubuntu image in docker

Videos

Building a Microservice using Node.js & Docker
https://www.youtube.com/watch?v=PJ95WY2DqXo

Building a Microservice using Node.js & Docker Part 2
https://www.youtube.com/watch?v=lss2rZ3Ppuk&spfreload=1

Intro to Docker Compose 2
https://www.meetup.com/Containers-101-meetup/events/229496607/

https://www.meetup.com/Containers-101-meetup/

### Docker commands

To list of docker images

`docker images`

To list running docker containers

`docker ps`

To list all / exited docker containers

`docker ps -a`

To get ip address of docker machine

`docker-machine ip`

To run a docker image

`docker run -i -t <image-name> <script>`

To run docker image with volume mounting from host os and container 

`docker run -i -t -v /c/Users/nirmal/data:host <image-name> <script>`

To run docker image with volume mounting from host os and container and port mapping between docker vm and container

`docker run -i -t -v /c/Users/nirmal/data:host -p 9000:3000 <image-name> <script>`

To run docker in detached mode or background

`docker run -d <image-name> <script>`

To attach to docker container 

`docker attach <container_id>`

To commit a container as docker image

`docker commit -a <username> <container-id> <name-of-image>:<tag> `
`eg: docker commit -a nirmal 974bc112398a ubuntu-node-microservice:0.1`

To run image in background with chnaged current directory and start script

`docker run -d -w <working-dir> -p 9000:3000 <image-name> <script>`
`eg : docker run -d -w /hello_microservice -p 9000:3000 ubuntu-node-microservice:0.1 npm start`

To stop a running container 

`docker stop <container-id>`

To execute a command in a already running docker container

`docker exec -it <container-id> <script>`

To create additional tag to docker image you created

`docker tag <image>:<old-tag> <image>:<additional-tag>`

To push created docker image to docker hub
`docker push <image-name>`

### Errors observed

_**Error node command not found in ubuntu **_

apt-get install node : will install it as nodejs

need to link nodejs to node

This happens if you apt-get install nodejs package from Ubuntu. This is not the latest 0.10.x version. Here is a solution which I verified works, as suggested here: project ungit issue 401

`sudo ln -s /usr/bin/nodejs /usr/bin/node`

Refer : https://github.com/websockets/ws/issues/458


_**Error in mounting host windows directories into docker container **_

By default, only the "c:\users\" directory is shared with the VirtualBox VM, so anything outside of that can't be used as a volume, unless you configured VirtualBox to share other directories

Refer : 

https://github.com/docker/docker/issues/12751

https://forums.docker.com/t/volume-mounts-in-windows-does-not-work/10693/93

https://docs.docker.com/docker-for-windows/#docker-settings



