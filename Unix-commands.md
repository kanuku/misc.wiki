##### Groups
```sh

# Getting the GUID for the docker group
getent group docker

# Or
cat /etc/group

# How to add a group with a GID group ?
groupadd -g 999 docker

#Next, add a user called jan to group developers:
useradd -G developers jan


```




