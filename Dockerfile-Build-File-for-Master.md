### Basic build for a radare2 container

To build your own radare2 docker image, cat the code below into a Dockerfile (radare2.docker), and run the following command:
```
cd doc ; docker build .
```

Windows and OSX users must use boot2docker

```
boot2docker init
boot2docker start
$(boot2docker shellinit)
```

For everyone; Build docker image with:
```
cd radare2/doc
docker build .
```
Run the docker image:
```
docker images
export DOCKER_IMAGE_ID= docker images | awk '{print $3}'|head -n2 | tail -n1`
docker -ti ${DOCKER_IMAGE_ID} bash
```
Run the web server stand-alone:
```
docker run -ti -p 127.0.0.1:9090:9090 -v "$(pwd):/tmp" radare/radare2 r2 -qc=h -e http.bind=0.0.0.0 -A /tmp/my_executable
# you now can visit http://127.0.0.1:9090/
```
Once you quit the bash session get the container id with:
```
docker ps -a | grep bash
```
To get into that shell again just type:
```
docker start -ai <containedid>
```
To share those images:
```
docker export <containerid> | xz > container.xz
xz -d < container.xz | docker import -
```