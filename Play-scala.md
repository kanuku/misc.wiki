[Best Configuration resource](https://github.com/playframework/playframework/blob/5d7adcbc246323310f6c9a9ef26555902e0ba3dc/documentation/manual/detailedTopics/configuration/Configuration.md)
[Tut 1](https://github.com/swagger-api/swagger-core/tree/v1.3.12/samples/scala-play2)  
[Tut 2](http://queirozf.com/entries/using-swagger-api-docs-with-play-2-scala-examples-reference)  
[Annotations-documentation](https://github.com/swagger-api/swagger-core/wiki/Java-JAXRS-Quickstart)  
[How-to create a Hateos-client](http://jamesadam.me/blog/getting-scala-hateoas-and-json-to-work-together/)  
[create-play-module](http://fizzed.com/blog/2013/07/play-framework-module-maven-central)  
[play-http-client](https://www.playframework.com/documentation/2.3.x/ScalaWS)  
[Handling url parameters](http://stackoverflow.com/questions/16301211/handling-freeform-get-url-parameters-in-play-2-routing)  
[play-json](http://mandubian.com/2012/10/01/unveiling-play-2-dot-1-json-api-part2-writes-format-combinators/)
 
#### 1. Create a new project
```sh
$ > activator new tutorial play-scala
```
***
#### 2. Include swagger-ui in the project
###### Checkout swagger-ui project 
```sh
$ > git clone git@github.com:swagger-api/swagger-ui.git
```
###### Copy swagger-ui dist folder to project
```sh
$ > cp -r swagger-ui/dist tutorial/public/swagger
```


###### Copy the default swagger landing page to the project
```sh
$ > cp swagger-ui/dist/index.html tutorial/app/views/swagger.scala.html
```

###### Change the swagger landing page `tutorial/app/views/swagger.scala.html`
```sh
# Add this line to the top of the beginning of the file
@import play.api.Play.current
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


###### Open a route to Swagger-api
```sh
# Add next line to conf/routes file
GET     /api-docs               controllers.ApiHelpController.getResources
```
***

#### 3. Add a new repository endpoint
###### Create file tutorial/app/controllers/Repository.scala
```sh
$ > touch tutorial/app/controllers/Repository.scala
```
###### Add [this content](https://gist.github.com/kanuku/69793d19805837a4a5a6) to the file app/controllers/Repository.scala  

###### Open a route to this new endpoint
```sh
# Add next line to conf/routes file
GET   /v1/repositories               controllers.Repository.list
GET   /api-docs/v1/repositories      controllers.ApiHelpController.getResource(path = "/v1/repositories")
```
###### Mocking objects

[How to mock WS Client from play](http://stackoverflow.com/questions/25293758/how-to-mock-a-scala-singleton-object)



#### play-json
[Handling json errors gracefully](https://www.playframework.com/documentation/2.3.x/ScalaJson#Using-validation)

###### Handling default json object
```scala
....
(( JsPath \ "commitId" ) Reads.read[String])
and Reads.pure(None)
and Reads.pure("shop-ui")
....
```