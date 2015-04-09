

https://github.com/swagger-api/swagger-core/tree/v1.3.12/samples/scala-play2

##### How to integrate play 2.3.x with swagger ui
```sh
# Step 1 create dummy project
$ > activator new tutorial play-scala
```

##### Include the swagger-ui in the project
Option 1: [from here](https://github.com/swagger-api/swagger-ui/tree/master/dist)
```sh
# Option 2: checkout swagger-ui project
$ > git clone git@github.com:swagger-api/swagger-ui.git

# Then copy `swagger-ui/dist` distribution to `tutorial/public/swagger`
```
