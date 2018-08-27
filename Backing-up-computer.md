
#### Files to backup
```sh
mkdir -p /backup && \
mkdir -p /backup/misc && \
yes | cp -r ~/{.ssh,.dotfiles,.aws,.user-configurations} /backup && \
yes | cp ~/{.warprc,.zsh_history,.zshrc.,.gitignore_global,.gitconfig,.psql*} /backup  && \
yes | cp ~/.m2/{settings-security.xml,settings.xml} /backup/misc
```



#### Restoring the backup
```sh


```