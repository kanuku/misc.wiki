

[link to example](https://github.com/swagger-api/swagger-core/tree/v1.3.12/samples/scala-play2)


### Integrating play 2.3.x with swagger-ui

###### Create a new project
```sh
$ > activator new tutorial play-scala
```

###### Include swagger-ui in the project
```sh
# Step 1: Checkout swagger-ui project
$ > git clone git@github.com:swagger-api/swagger-ui.git

# Step 2: Checkout swagger-ui project
$ > cp -r swagger-ui/dist tutorial/public/swagger

# Step 3: Checkout swagger-ui project
$ > cp swagger-ui/dist/index.html tutorial/app/views/swagger.scala.html
```

###### Include swagger-play2 library 
```scala
name := """tutorial"""

version := "1.0-SNAPSHOT"

lazy val root = (project in file(".")).enablePlugins(PlayScala)

scalaVersion := "2.11.1"

libraryDependencies ++= Seq(
  jdbc,
  anorm,
  cache,
  ws,
  "com.wordnik"     %% "swagger-play2"       % "1.3.12"
)
```


###### Open http a route to Swagger-api
```sh
# Add next line to conf/routes file
GET     /api-docs               controllers.ApiHelpController.getResources
```


###### Add a new repository endpoint

```sh
# Step 1: Create file app/controllers/Repository.scala
$ > touch tutorial/app/controllers/Repository.scala
```
###### Add [this content](https://gist.github.com/kanuku/69793d19805837a4a5a6) to the file app/controllers/Repository.scala  

