## Controllers
#### Creating a new Controller
* Controller functions may utilize [Decorators](#decorators) within eta core.
* Controllers need to extend [`eta.IHttpController`](#ihttpcontroller).
* Create a new Controller by utilizing the controller decorator `@eta.mvc.controller()` to define a controller class and `@eta.mvc.route("/route to the new controller")`
* Controllers should be defined within a `Controller` subdirectory within the module, utilizing subdirectories within `Controller` as necessary.
* Controller classes should be named so as to identify for which object they provide functionality.
* Controller functions should be clearly named to state what purpose they serve. (IE: login, logout, getData)

#### Setting up a new Controller
Controllers should define functionality for the module in which they are created, that will be used to communicate back and forth between the server and/or database. Functions such as login, logout, and session manipulation should all be performed within a controller, both for reusability and improved functionality obscurification.
* Create a new `.ts` file within the `controller` subdirectory, naming it according to the _eta_ standards.
* Import `eta` and `typeorm`, as well as any other needed libraries.
* Use both the `controller` and `route` decorators to define needed functionality pre-built into _eta_ for controllers.
* All controller methods should return a `Promise` and be `async`, so as to prevent backup when communicating with the server or database. Promises allow the method to release control without having all external calls completed and async allows functionality to return to the method after relinquishing control while waiting for a server call.

### Decorators
Decorators are functions built expressly with reusability in mind. The `eta api` library has decorator functions for a variety of tasks that can be utilized to simplify writing controllers and regular functions. Decorators may be added to modules via `.ts` files within the `api` subdirectory within the modules.
* Create a new `.ts` file within the `api` subdirectory, naming it accord to the _eta_ standards and create a class accordingly.
* Write a method, naming it what you would like your decorator method to do, using the following syntax:
    ```typescript
    public static _method name_(): _return type_ { 
        return function(target: _target type_, propertyKey: string, descriptor: _property descriptor_): _return type_ {
            // function logic
        }
    } // target type in most cases will be IHttpController or typeof IHttpController
    ```
* To use a decorater once created, import the file with the desired decorator, then above whichever method or class you would like to add the desired functionality to, type `@_decorator name_()` above the method you want to decorate, and the decorator will automatically run when the method is called.

### IHttpController
---
* Express-based HTTP(S) controller.
* Extends `IRequestHandler`.
* Defines the HTTP(S) route, server, and any parameters needed to handle HTTP requests without having to define those items repeatedly. Required within controllers and modules to communicate with an _eta_ instance.
* Route property is the HTTP route to the server.
* Server property is the WebServer host name.
* Params are needed keys or tags to complete requests.