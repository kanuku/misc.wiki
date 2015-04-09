[link to example](https://github.com/swagger-api/swagger-core/tree/v1.3.12/samples/scala-play2)


### 1. Create a new project
```sh
$ > activator new tutorial play-scala
```
***
### 2. Include swagger-ui in the project
###### Checkout swagger-ui project 
```sh
$ > git clone git@github.com:swagger-api/swagger-ui.git
```
###### Copy swagger-ui folder project
```sh
$ > cp -r swagger-ui/dist tutorial/public/swagger
```


###### Checkout swagger-ui project
```sh
$ > cp swagger-ui/dist/index.html tutorial/app/views/swagger.scala.html
```

###### Include swagger-play2 library into the project like [this](https://gist.github.com/kanuku/73eb42e7c1ccc25dbafa):
```scala
...
libraryDependencies ++= Seq(
  jdbc,
  anorm,
  cache,
  ws,
  "com.wordnik"     %% "swagger-play2"       % "1.3.12"
)
...
```


###### Open http a route to Swagger-api
```sh
# Add next line to conf/routes file
GET     /api-docs               controllers.ApiHelpController.getResources
```
***

### 3. Add a new repository endpoint

```sh
# Step 1: Create file app/controllers/Repository.scala
$ > touch tutorial/app/controllers/Repository.scala
```
###### Add [this content](https://gist.github.com/kanuku/69793d19805837a4a5a6) to the file app/controllers/Repository.scala  
