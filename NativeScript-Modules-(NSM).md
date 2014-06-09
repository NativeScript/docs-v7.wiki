# NativeScript Modules (NSM)
Accessing native APIs directly from JavaScript is cool but this means you should have deep knowledge of the underlying Android and iOS APIs in order to know what to call when. NativeScript modules are JavaScript APIs providing common abstractions over concrete platform-specific APIs. This way developers can write same code once and deploy it to each platform. This approach eliminates the necessity to master different programing languages and frameworks to have your app available for each platforms. It is the module that provides the specific implementations behind the common APIs.

## Using the NS Modules
To access a module you need to require it. The NativeScript runtime implements the [CommonJS specification](http://wiki.commonjs.org/wiki/Modules/1.1)for loading JavaScript modules.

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