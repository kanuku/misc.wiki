#### See how much space your docker container is using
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
# Removes the current image
rm .boot2docker/boot2docker.iso
```
***


Docker

RUN echo /bin/bash service jenkins start >> /etc/bash.bashrc

CMD /usr/sbin/sshd -D


docker ps - List containers


docker stop $(docker ps -a -q)  - stop all containers
docker rm $(docker ps -a -q) - remove all containers
docker build -t imageName . - create docker imageName in current dir
docker ps -a – shows all containers
docker images – all downloaded images
docker rm <container hash/name> – remove container
docker rmi <image hash> – remove image
docker build <path to Dockerfile dir> – build image from docker file
docker run <image name> <command> – run container from image (every run runs new container)
docker start/stop/kill/attach <container hash/name> – starts/stops/kills/attaches to container

docker build -t [tagname] [Dockerfile]

docker run -t  -i [..]  - 
	the -i flag allows us to make an interactive connection by grabbing the standard in (STDIN) of the container.
	the -t flag assigns a pseudo-tty or terminal inside our new container

docker run -d -P training/webapp python app.py
	the -d flag tells Docker to run the container in the background
	the -P flag tells Docker to map any required network ports inside our container to our host

docker logs [container name] - Fetches the logs of a container

wget http://zalando-07091.local:8080/jnlpJars/jenkins-cli.jar && java -jar jenkins-cli.jar -s http://127.0.0.1:8080/ list-plugins

ssh  z-ci-cd.zalando

/usr/share/jenkins/jenkins.war

https://stash.zalando.net/projects/CD




# To log into the container
docker exec -it <container_name> bash


# To see the loggings

docker logs <containername>



***
# Getting the Image name from a created docker image
```sh
docker inspect --format "{{ .Config.Image }}" container name
```
