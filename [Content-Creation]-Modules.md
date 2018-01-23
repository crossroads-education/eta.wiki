Modules give you an easy method to organize your code in an MVC interface. One Eta instance can include many different modules, so you can create multiple individual projects with the same server and database.

## Creating a new module
* Create a blank module with `eta generate module <module-name>`
* Create required directories for the chosen module items out of the following:
  * Models
  * Controllers
  * Static (js and css)
  * Views
  * Lifecycle
  * Transformers
* Set up eta.json with required data (explanation below)
* Install any needed client-side packages with a `--save` flag to add them to the package.json

See the following pages for directions on creating further content in the new module items:
* [Models](https://github.com/crossroads-education/eta/wiki/%5BContent-Creation%5D-Models)
* [Views](https://github.com/crossroads-education/eta/wiki/%5BContent-Creation%5D-Views)

## Setting up eta.json
* **css**: list of CSS redirect mappings
  * Format: `<library name>: <link>`
  * Example: `"bootstrap": "https://cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/3.3.7/css/bootstrap.min.css"`
* **redirects**: redirect definitions 
  * Format: `<original-url>: <redirected-url>`
  * Example: `"/home/index": "/home/otherPage"` would redirect from index to otherPage
* **dirs**: directory definitions for added module items
* **name**: the actual name of the module, matching the name in the file system
* **dependencies**: modules that this module requires
  * Format: `username/repository`
  * Currently only Github repositories are supported
