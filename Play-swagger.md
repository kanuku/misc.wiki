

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


##### Add a new repository endpoint

```sh
# Step 1: Create file app/controllers/Repository.scala
$ > touch tutorial/app/controllers/Repository.scala
```


```scala
# Add this content to the file app/controllers/Repository.scala
package controllers

import play.api.mvc.Action
import play.api.mvc.Controller
import elasticsearch.Client
import play.api.libs.json._

object Repository extends Controller with JsonModel {

  def list = Action {
     Ok( Json.prettyPrint(Json.toJson(Client.repositories)))
  }

}

/**
 * The model
 *
 */

case class Repository(url: String, commits: List[Commit])
case class Commit(id: String, message: String, author: Author)
case class Author(name: String, email: String)

/**
 * JsonModel trait provides an easy way of getting the implicit json-convertors for the model objects.
 * By inheriting from this trait, you get the json-convertors by default in scope.
 */
trait JsonModel {
  import play.api.libs.functional.syntax._
  import play.api.libs.json._

  //Author
  implicit val authorWrites: Writes[Author] = (
    (JsPath \ "name").write[String] and
    (JsPath \ "email").write[String])(unlift(Author.unapply))

  implicit val authorReads: Reads[Author] = (
    (JsPath \ "name").read[String] and
    (JsPath \ "email").read[String])(Author.apply _)

  //Commit
  implicit val commitWrites: Writes[Commit] = (
    (JsPath \ "id").write[String] and
    (JsPath \ "message").write[String] and
    (JsPath \ "author").write[Author])(unlift(Commit.unapply))

  implicit val commitReads: Reads[Commit] = (
    (JsPath \ "id").read[String] and
    (JsPath \ "message").read[String] and
    (JsPath \ "author").read[Author])(Commit.apply _)

  //Repository
  implicit val repositoryWrites: Writes[Repository] = (
    (JsPath \ "url").write[String] and
    (JsPath \ "commits").write[List[Commit]])(unlift(Repository.unapply))

  implicit val repositoryReads: Reads[Repository] = (
    (JsPath \ "url").read[String] and
    (JsPath \ "commits").read[List[Commit]])(Repository.apply _)

}

/**
 * Client
 */

object Client {

  
  //This is just some dummy data
  private var list: List[Repository] = {
    List(
      Repository("zalando-bus",
        List(
          Commit("a162117sasd8q96wq55sdhh", "CD-1347", Author("Peter Janssen", "peterJanssen@gmail.com")),
          Commit("182931627sasd8q96we5qas891", "CD-2354", Author("Peter Janssen", "peterJanssen@gmail.com")))),
      Repository("zalando-automata",
        List(
          Commit("18293g7fd5a7765", "CD-9954", Author("Peter Janssen", "peterJanssen@gmail.com")),
          Commit("716623ahskj15274jk", "CD-6693", Author("Peter Janssen", "peterJanssen@gmail.com")))))
  }

  def repositories = list
} 

```

