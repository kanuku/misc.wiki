
#### Files to backup
```sh
mkdir -p /backup && \
mkdir -p /backup/hidden-files && \
mkdir -p /backup/Keychain && \
mkdir -p /backup/.ssh && \
mkdir -p /backup/.credentials && \
mkdir -p /backup/.dotfiles && \
mkdir -p /backup/.aws && \
mkdir -p /backup/.sbt && \
mkdir -p /backup/.viminfo && \
mkdir -p /backup/Calendars

cp -r ~/Library/Keychain /backup/Keychain && \
cp -r ~/.ssh /backup/.ssh && \
cp -r ~/.credentials /backup/.credentials && \
cp -r ~/.dotfiles /backup/.dotfiles && \
cp -r ~/.aws /backup/.aws && \
cp -r ~/.sbt /backup/.sbt && \
cp -r ~/.viminfo /backup/.viminfo && \
cp -r ~/Library/Calendars /backup/Calendars

cp ~/.warprc /backup/hidden-files/.warprc && \
cp ~/.zsh_history /backup/hidden-files/.zsh_history && \
cp ~/.zshrc /backup/hidden-files/.zshrc && \
cp ~/.vim /backup/hidden-files/.vim


```



#### Restoring the backup
```sh


```