#### Uploading files to host
```sh
scp -r test.tgz ubuntu@10.144.106.240:/tmp/
```

***
#### Archiving with tar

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

#### Archiving with zip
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
