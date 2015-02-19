[how to delete images](https://docs.docker.com/reference/api/registry_api/)




##### See how much space your docker container is using
```sh
sudo du -d 2 -h /var/lib/docker/devicemapper | grep `docker inspect -f "{{.Id}}" fashion-advice-master`
```
***

Mounts `/tmp/jenkins` folder from the host machine to `/var/jenkins_home` on the host machine.  
```sh
docker run -it  -v /tmp/jenkins:/var/jenkins_home busybox
```
***
```sh
#### Removes the current image
rm .boot2docker/boot2docker.iso
```
***
```sh
#### To log into the container
docker exec -it <container_name> bash
```
***
```sh
#### To see the loggings
docker logs <containername>
```

***
```sh
#### Extracting image name from docker container

docker inspect --format "{{ .Config.Image }}" container name
```
