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