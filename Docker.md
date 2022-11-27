## How to get into a Docker Container?

### If the container has already exited (maybe due to some error), you can do

$ docker run --rm -it --entrypoint /bin/ash image_name
or

$ docker run --rm -it --entrypoint /bin/sh image_name
or

$ docker run --rm -it --entrypoint /bin/bash image_name

### To bash into a running container, type this:

docker exec -it container_name /bin/bash
or

docker exec -it container_name sh

### [How can I delete all local Docker images?](https://stackoverflow.com/questions/44785585/how-can-i-delete-all-local-docker-images)

Unix


To delete all containers including its volumes use,

docker rm -vf $(docker ps -aq)
To delete all the images,

docker rmi -f $(docker images -aq)
Remember, you should remove all the containers before removing all the images from which those containers were created.

Windows - Powershell

docker images -a -q | % { docker image rm $_ -f }
Windows - Command Line

for /F %i in ('docker images -a -q') do docker rmi -f %i
