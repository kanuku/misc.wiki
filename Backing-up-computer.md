
Files to backup
```sh
mkdir -p /backup
mkdir -p /backup/hidden-files
mkdir -p /backup/Keychain
mkdir -p /backup/.ssh
mkdir -p /backup/.credentials
mkdir -p /backup/.dotfiles
mkdir -p /backup/.aws
mkdir -p /backup/.sbt
mkdir -p /backup/.viminfo
mkdir -p /backup/Calendars

cp -r /Users/myuser/Library/Keychain /backup/Keychain
cp -r /Users/myuser/.ssh /backup/.ssh
cp -r /Users/myuser/.credentials /backup/.credentials
cp -r /Users/myuser/.dotfiles /backup/.dotfiles
cp -r /Users/myuser/.aws /backup/.aws
cp -r /Users/myuser/.sbt /backup/.sbt
cp -r /Users/myuser/.viminfo /backup/.viminfo
cp -r /Users/myuser/Library/Calendars /backup/Calendars

cp /Users/myuser/.warprc /backup/hidden-files/.warprc
cp /Users/myuser/.zsh_history /backup/hidden-files/.zsh_history
cp /Users/myuser/.zshrc /backup/hidden-files/.zshrc
cp /Users/myuser/.vim /backup/hidden-files/.vim


```


