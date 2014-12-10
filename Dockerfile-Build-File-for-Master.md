### Basic build for a radare2 container

To build your own radare2 docker image, cat the code below into a Dockerfile (radare2.docker), and run the following command:
```
cd doc ; docker build .
```

Windows and OSX users must use boot2docker

```
$ boot2docker init
$ boot2docker start
 (.. wait a bit ..)
 (.. copy paste the environment variables ..)
```

For everyone; Build docker image with:
```
$ docker build .
```
Run the docker image:
```
$ docker images
$ export DOCKER_IMAGE_ID= docker images | awk '{print $3}'|head -n2 | tail -n1`
$ docker -ti ${DOCKER_IMAGE_ID} bash
```
Once you quit the bash session get the container id with:
```
$ docker ps -a | grep bash
```
To get into that shell again just type:
```
$ docker start <containedid>
$ docker attach <containedid>
```
To share those images:
```
$ docker export <containerid> | xz > container.xz
$ xz -d < container.xz | docker import -
```