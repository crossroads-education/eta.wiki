The directory for static files can include a few folders - our convention is to name them `css`, `js`, and `img`. These will contain whatever files you need to do all of the client side programming.

Client-side JS can be set up (skipping most of the steps below) by running `eta generate clientjs <module-name>` (in Eta CLI v1.2+ only).

## Using the static files
* If your views extend from the layout in eta-web-shared, any files in css and js will link to views with the same path
  * Path must be identical after `static/js/` and after `views/`
  * Ex: `views/main/page.pug` will include a link to `static/css/main/page.css` and `static/js/main/page.js`. 

## Manual setup for client-side JS files
* "js" files will be written in Typescript and have the file ending ".ts". New files must be compiled after creation using `eta compile client`
  * A JSON file titled "tsconfig.json" must be created inside static/js to enable auto-compiling every time the file is saved after creation. For quick setup, that file should contain the following: 
    ```JSON
    {
        "compilerOptions": {
            "target": "es5",
            "module": "system",
            "moduleResolution": "classic",
            "noFallthroughCasesInSwitch": true,
            "noImplicitAny": true,
            "noImplicitReturns": true,
            "preserveConstEnums": true,
            "sourceMap": true
        },
        "compileOnSave": true,
        "buildOnSave": false,
        "atom": {
            "rewriteTsconfig": false
        }
    }
    ```
* Within a given file you can utilize your api controllers to send or retrieve data dynamically using [ajax get/post requests](https://www.w3schools.com/jquery/jquery_ajax_get_post.asp)
  * The URL for an API request must match the route set in a controller followed by the function name
* Any necessary client-side packages will be installed within that module specifically. 
  * To install them properly and enable saving your packages as project dependencies, create a JSON file titled "package.json" inside `static/js` containing the following:
    ```json
    {
        "name": "<module-name>-js",
        "version": "0.0.1",
        "description": null,
        "license": null,
        "repository": null,
        "devDependencies": {},
        "dependencies": {}
    }
    ```
  * When installing a package, include `--save` as a flag to automatically add it to this list of dependencies; other flags include `-P` if it's for production and `-D` if it's for development only
  * Any client side packages require the additional `@types` package installed only as a development package, otherwise Typescript won't be able to compile them properly
