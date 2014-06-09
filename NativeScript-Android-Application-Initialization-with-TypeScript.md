### The Typescript application
Every Typescript application starts with calling a `init` method of a global `app` object.

```JavaScript
var mainActivity = require("/app/MainActivity.js");

app.init({
	
	getActivity: function(intent) {
		if (intent.getAction() == android.content.Intent.ACTION_MAIN) {
			return mainActivity.MainActivity;
		}
		else {
			fail("Unknown action");
		}
	}
});
```

**com.tns.NativeScriptApplication** is a special class extending android.app.Application and is specified inside the NativeScript Application.manifest as the application class.
The implementation object that you provide as argument of the app.init() method can override any method of android.app.Application class when needed. For example:

```Javascript
app.init({
	
	getActivity: function(intent) {
	},
	
	onCreate : function() {
	},
	
	onConfigurationChanged: function(newConfig) {
	},
	
	onTerminate: function(level) {
	}
});
```

The Activity that is returned from getActivity is any Typescript object extending com.tns.NativeScriptActivity. This is special class that NativeScript provides that extends android.app.Activity class and is specified in the Application.manifest file. 

Here is a full example of a Typescript activity class

```JavaScript
/// <reference path="android17.d.ts"/>
/// <reference path="nativescript.d.ts"/>

export class MainActivity extends com.tns.NativeScriptActivity {
   public onCreate() {
		super.onCreate(null);
		
		var layout = new android.widget.LinearLayout(this);
		layout.setOrientation(android.widget.LinearLayout.VERTICAL);
		this.setContentView(layout);
		
		var textView = new android.widget.TextView(this);
		textView.setText("Hit the button");
		layout.addView(textView);
		
		var button = new android.widget.Button(this);
		button.setText("Hit me");
		layout.addView(button);
		var counter = 0;
		button.setOnClickListener(new android.view.View.OnClickListener({
			onClick:  function() {
              button.setText("Hit count " + ++counter);
            }
		}));
   }
}	
```
Notice that you should reference `android17.d.ts` and `nativescript.d.ts` definition files in order for the typescript file to compile correctly.


# Typescript specifics:
* Calling supper is done using `super.` unlike javascript `this.super`
```Javascript
   public onCreate() {
	  super.onCreate(null);
	  ......
   }
```
* `Require` vs `Import` in NativeScript applications.

 NativeScript modules are referenced with require. Import is used to reference pure Typescript modules.
```Javascript
var mainActivity = require("/app/MainActivity.js"); //a nativescript module
import animals = require("animals"); //a typescript module
```

Notice that you require the javascript file that is the output of the Typescript compiler.