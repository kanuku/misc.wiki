
Files to backup
```sh
mkdir -p /backup
mkdir -p /backup/Keychain
mkdir -p /backup/.ssh
mkdir -p /backup/.credentials
mkdir -p /backup/.dotfiles
mkdir -p /backup/.aws
mkdir -p /backup/.sbt

cp -r /Users/myuser/Library/Keychain /backup/Keychain
cp -r /Users/myuser/.ssh /backup/.ssh
cp -r /Users/myuser/.credentials /backup/.credentials
cp -r /Users/myuser/.dotfiles /backup/.dotfiles
cp -r /Users/myuser/.aws /backup/.aws
cp -r /Users/myuser/.sbt /backup/.sbt

```