#### Uploading files to host
```sh
scp -r test.tgz ubuntu@10.144.106.240:/tmp/
```

***
#### Archiving with tar
Compress everything in the current directory
```sh
tar cvzf [filename.tgz] .
```

List files
```sh
tar --list -f mytarfile.tgz
```

Uncompress
```sh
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
