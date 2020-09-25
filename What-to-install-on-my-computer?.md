```sh
# Install command line tools
brew install maven iterm2 zsh sbt

# Install others
brew cask install atom spectacle

```
##### General purpose
 * 
 * Spectacle
 * 

##### Command line tools
 * Home brew
 * Iterm2
 * zsh


##### For development
* IntelliJ
  * scala
  * maven plugin
* maven
* sbt



### Doing own aliases
```

alias kube=kubectl
complete -F __start_kubectl kube



# kubernetes dev
kfront() {
  kube --namespace=frontend $@
}
kg() {
  kube --namespace=gateway $@
}
kb() {
  kube --namespace=backend $@
}
kint() {
  kube --namespace=internal $@
}
# kubernetes switch context
switch() {
  kube config use-context $@
}

kblf() {
  kb logs --follow $@
}

kbgp() {
  kb get pods $@
}


kbl() {
  kb logs $@
}


```