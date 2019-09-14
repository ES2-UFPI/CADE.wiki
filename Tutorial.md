## Setting up Ionic 4
### Enviroment & Hello World
* Install [Node.js](https://nodejs.org/en/).
* Install Ionic with: npm install -g ionic
* Create your app with: ionic start myApp blank
* Test your app in a browser with: ionic serve --lab
...
* [Project Structure](https://ionicframework.com/docs/building/scaffolding)
* [Components](https://ionicframework.com/docs/components)

### Useful Stuff
* [Creating new pages](https://ionicframework.com/docs/building/scaffolding)
* [Angular navigation](https://ionicframework.com/docs/angular/navigation)
* [Consuming api](https://www.freecodecamp.org/news/how-to-build-your-first-ionic-4-app-with-api-calls-f6ea747dc17a/)
* [Local Persistence](https://ionicframework.com/docs/building/storage)

## Setting up Springboot
### Enviroment & Hello World
* [Install Maven](https://maven.apache.org/download.cgi)
* [Create a project](https://start.spring.io/)
  * Web, DevTools, RestRepositories, sqlDriver
* Create class:

      @RestController
      public class HelloController {

         @RequestMapping("/")
         public String index() {
            return "Hello World";
         }
      }
* Run as a normal java application

### Database Integration
* [MySql Example](https://spring.io/guides/gs/accessing-data-mysql/)