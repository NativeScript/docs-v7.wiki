# NativeScript Modules (NSM)
Accessing native APIs directly from JavaScript is cool but this means you should have deep knowledge of the underlying Android and iOS APIs in order to know what to call when. NativeScript modules are JavaScript APIs providing common abstractions over concrete platform-specific APIs. This way developers can write same code once and deploy it to each platform. This approach eliminates the necessity to master different programing languages and frameworks to have your app available for each platforms. It is the module that provides the specific implementations behind the common APIs.

## Using the NS Modules
To access a module you need to require it. The NativeScript runtime implements the [CommonJS specification](http://wiki.commonjs.org/wiki/Modules/1.1) for loading JavaScript modules.

The following snippet demonstrates how to access the built-in “http” module and download a JSON object from the internet:
```JavaScript
var http = require("http");
http.getJSON("http://httpbin.org/get").then(function (result) {
	// result is JSON object
}).fail(function (e) {
// Argument (e) is Error!
    	console.log(e);
});
```
The asynchronous APIs across NSM are implemented via promises which are first-class citizens in ECMA Script 6 specifications.

## NativeScript Core Modules
Currently available are several built-in modules providing access to various native APIs. We call them “Core Modules” as they are the building blocks for almost any type of application.

Here is a list with these modules:
* [Application](https://github.com/NativeScript/docs/tree/master/application) <br/>Provides an abstraction over the specific native Application objects and exposes common events for the application lifecycle.
* [Console](https://github.com/NativeScript/docs/blob/master/Console.md) <br/>Enables various output functions to the console of the development IDE. There is a console object available in the global context for easier access.
* [File System](https://github.com/NativeScript/docs/tree/master/file-system) <br/>Provides access over the file system of the currently targeted platform.
* [Http](https://github.com/NativeScript/docs/tree/master/http) <br/>Provides access to http web requests and exposes shortcut functions like getJSON, etc.
* [Image Source](https://github.com/NativeScript/docs/tree/master/image-source) <br/>Provides an abstraction over the raw image data objects used in the native frameworks.
* [Local Settings](https://github.com/NativeScript/docs/tree/master/local-settings) <br/>Provides an abstraction over the shared (user) preferences per application.
* [Location](https://github.com/NativeScript/docs/tree/master/location) <br/>Provides an abstraction over the geo-location access APIs.
* [Timer](https://github.com/NativeScript/docs/tree/master/timer) <br/>Provides JavaScript well-known functions like setTimeout and setInterval. These function are available in the global context directly.