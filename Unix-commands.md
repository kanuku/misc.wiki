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

#### Find filename
```sh
find . -name '*oute*.class'
```


##### Copy hidden files and folders only
```sh
cp -r /home/<user>/.[^.]* /home/<user>/backup_hidden/
```

[chmod](http://support.hostgator.com/articles/cpanel/how-to-change-permissions-chmod-of-a-file)