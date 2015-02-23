##### How to backup jenkins (Home folder)
[Blog](http://www.emilsit.net/blog/archives/store-hudson-configuration-in-git/)  
[Files to ignore](https://gist.github.com/sit/780105)  
[Jenkins S3 backup plugin](http://www.clausconrad.com/blog/backup-jenkins-configuration-to-s3)  


```sh
# Grep logging from jenkins
tail -n 500 /var/log/messages | grep -i jenkins
```
