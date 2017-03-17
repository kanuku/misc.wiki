##### Sending a task to background
```sh
nohup task.sh &
# Runs in background, output goes to nohup.out in current directory. Continues to run when you log out.
```

##### Groups
```sh

# Getting the GUID for the docker group
getent group docker
# Or
cat /etc/group

# How to add a group with a GID group ?
groupadd -g 999 docker

#Next, add a NEW user called jan to group developers:
useradd -G developers jan

# Add existing user to existing group
gpasswd -a developers jan
# Or
usermod -aG developers jan

```




##### Users
```sh
# List all users
cat /etc/passwd

# Delete user with home directory
userdel -r username
```

##### Find filename
```sh
find . -name '*oute*.class'
```

##### Synchronize folder
```sh
rsync -a source dest
```

***

##### Copy hidden files and folders only
```sh
cp -r /home/<user>/.[^.]* /home/<user>/backup_hidden/
```

[chmod](http://support.hostgator.com/articles/cpanel/how-to-change-permissions-chmod-of-a-file)



##### Uploading files to host
```sh
scp -r test.tgz ubuntu@10.144.106.240:/tmp/
```

***
##### Archiving with tar

```sh
# Compress everything in the current directory
tar cvzf [filename.tgz] .
```


```sh
# List files in archive
tar --list -f mytarfile.tgz
```


```sh
# Uncompress archive
tar zxvf server-farm-credentials.tgz
```

***

##### Archiving with zip
Create zip file from current dir
```sh
zip -r settings.zip .
```
List zipped files
```sh
unzip -l settings.zip
```

Unzip file
```sh
unzip settings.zip
```  

Get size of directory
```sh
du -sh directory_name
```

***

##### How to replace boot with an old kernel
[see here](http://statusq.org/archives/2012/10/24/4584/)
***

##### GPG Encryption

[how to manage it?](https://fedoraproject.org/wiki/Creating_GPG_Keys)



#### Size of directory/files

```sh
du -h / --max-depth=1 2> >(grep -v 'Permission denied\|No such file or directory') | sort -hr
```

#### Deleting application logs

```sh
sudo rm -fr /var/log/application.log.*

```