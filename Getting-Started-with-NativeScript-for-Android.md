* [Overview](#overview)
* [How to instantiate a class] (#how-to-instantiate-a-class)
* [How to inherit from class] (#how-to-inherit-from-class)
* [How to implement an interface] (#how-to-implement-an-interface)
* [How to call Java variadic methods] (#how-to-call-java-variadic-methods)
* [How to structure your app] (#how-to-structure-your-app)
* [Property enhanced syntax] (#property-enhanced-syntax)
* [Exception handling] (#exception-handling)
* [Numeric type conversions] (#numeric-type-conversions)
* [NativeScript cast functions] (#nativescript-cast-functions)
* [Known issues] (#known-issues)
* [Troubleshooting] (#troubleshooting)

### Overview

Java and JavaScript share a lot of common syntax which makes using NativeScript very familiar to existing Android developers.

### How to instantiate a class

This example shows how to create an instance of Button class using NativeScript.

```JavaScript
    var context = …
    var btn = new android.widget.Button(context);
```

Here is the same code you would normally write in Java for Android.

```Java
    import android.content.Context;
    import android.widget.Button;
    …
    Context context = …;
    Button btn = new Button(context);
```

To make your code less cluttered, we would recommend to use aliases such as follows:

```JavaScript
    var Button = android.widget.Button;

    var context = …
    var btn = new Button(context);
```

The next example shows how to create an instance of Java nested class using NativeScript.

```JavaScript
    var context = …;

    var loader = new android.content.Loader(context);
    var observer = loader.ForceLoadContentObserver();
```

Here is the same code if you write in Java for Android.

```Java
    import android.content.Loader;
    import android.content.Loader.ForceLoadContentObserver;

    Context context = …;
    Loader loader = new Loader(context);
    ForceLoadContentObserver observer = loader.new ForceLoadContentObserver();
```


### How to inherit from class

This example shows how to inherit from Java class and create an instance of the derived class.

```Java
    import android.widget.Button;
    public class MyButton extends Button {
        @Override
        public void setEnabled(boolean enabled) {
	    // do something		
        }
    }
    …
    MyButton btn = new MyButton(context);
```

Here is how you create a derived class using NativeScript.

```JavaScript
    var MyButton = new android.widget.Button.extends({
        setEnabled: function(enabled) {
            // do something
        }
    });
    …
    var btn = new MyButton(context);
```

The `extends` function accepts a single parameter which is called implementation object. An implementation object can be used to extend a single class only. To overwrite a method of the base class you create a property of type function with the same name as the name of overwritten method.

The next sample shows how to overwrite an overloaded method in Java.

```Java
    import android.widget.Button;
    public class MyButton extends Button {
        @Override
        protected boolean awakenScrollBars() {
            return true;
        }

        @Override
        protected boolean awakenScrollBars(int startDelay, boolean invalidate) {
            return true;		
        }
    }
    …
    MyButton btn = new MyButton(context);
```

Here is the code to overwrite an overloaded method using NativeScript.

```JavaScript
    var MyButton = new android.widget.Button.extends({
        awakenScrollBars: function() {
            if (arguments.length == 1) {
               // awakenScrollBars()
            } else if (arguments.length == 2) {
               // awakenScrollBars(int startDelay, boolean invalidate)
            }
            return true;
        }
    });
    …
    var btn = new MyButton(context);
```

All overloaded Java methods are mapped to a single method in JavaScript. The developer is responsible for the correct method resolution. The standard JavaScript practice is to define the function with an empty signature as shown above `awakenScrollBars: function() {` and to use `arguments` keyword in order to access the arguments.

NativeScript supports overwriting Java constructors as well. All Java constructors are mapped to `init` method in JavaScript. In order to distinguish whether your `init` handler is called from Java constructor or Java method NativeScript puts additional boolean argument at the end. If its value is `true` then `init` method is called from Java constructor, otherwise it is `false`.

```JavaScript
    var MyDatePicker = android.widget.DatePicker.extends({
        init: function() {
            var isConstructor = arguments[arguments.length - 1];
            if (isConstructor) {
                // we are called from Java constructor
            } else  {
                // we are called from Java init method
            }
        }
    });
```

To call a method of the base class you can use `this.super` property of the implementation object. Here is an example.

```JavaScript
    var MyButton = new android.widget.Button.extends({
        setEnabled: function(enabled) {
            this.super.setEnabled(enabled);
        }
    });
    …
    var btn = new MyButton(context);
```

In the sample above `this.super.setEnabled(enabled);` is equivalent to `super.setEnabled(enabled);` in Java.

You can add arbitrary properties to the implementation object and use them from overwritten method or other call sites.


### How to implement an interface

This example shows how you provide anonymous implementation for Java interface.

```Java
    button.setOnClickListener(new View.OnClickListener() {
       public void onClick(View v) {
           // Perform action on click
       }
    });
```

Here is the same code you use in NativeScript.

```JavaScript
    button.setOnClickListener(new android.view.View.OnClickListener({
      onClick:  function() {
         // Perform action on click
      }
    }));
```

Again, you can make an alias for `android.view.View.OnClickListener` to make your code less cluttered.

```JavaScript
    var OnClickListener = android.view.View.OnClickListener;
```

### How to call Java variadic methods

This examples shows how to define variadic method in Java.

```Java
    public class SomeClass {
      public String concatInts(int... args) {
        // concat the arguments into a string
      }
    }
```

During the build process Java compiler will modify `concatInts` signature as follows.

```Java
    public String concatInts(int[] args) {
        …
    }
```

Here is the example how to call Java variadic method using NativeScript.

```JavaScript
    var someClass = new SomeClass();
    var s = someClass.concatInts([1, 2, 3]);
```

### How to structure your app

NativeScript implements CommonJS module specification using `require` and `exports`.

```JavaScript
    // content of my_modules/math.js
    exports.add = function (x, y) { return x + y; }
```

```JavaScript
    // content of app.js
    var math = require("my_modules/math");

    var sum = math.add(1, 2);
```

Here is a high-level overview of the module resolution algorithm.

1. Checks for app/_modulePath_ and loads it if exists
2. Checks for app/_modulePath_/index.js and loads it if exists
3. Checks for tns_modules/_modulePath_ and loads it if exists
4. Checks for tns_modules/_modulePath_/index.js and loads it if exists
5. Otherwise it fails

NativeScript supports circular references as well. However, we recommend avoiding them.

### Property enhanced syntax

NativeScript provides enhanced syntax support for working with getter/setter Java properties.

```Java
    Object o = …;
    Class c = o.getClass();

    String name = c.getName();
```

In the following example you can omit `get` part from `getName` method and treat it like a regular JavaScript property.

```JavaScript
    var o = …;
    var c = o.getClass();

    var name1 = c.getName();
    var name2 = c.name;
```

### Exception handling

NativeScript provides transparent support for Java/JavaScript exception handling. When a Java exception is thrown it is converted to a  regular JavaScript `Error` object. The original Java exception object is accessible from `nativeException` property.

```JavaScript
    try {
        var btn = new android.widget.Button(null);
    } catch (e) {
        var javaEx = e.nativeException;
        var msg = javaEx.getMessage();
        …;
    }
```

JavaScript exception can be propagated back to the native Java side. In this case they will be propagated as unchecked exception of `com.tns.NativeScriptException` type.

```JavaScript
    var MyButton = new android.widget.Button.extends({
        setEnabled: function(enabled) {
            throw new Error("Exception from setEnabled");
        }
    });
```

### Numeric type conversions

Java to JavaScript numeric conversions:
* byte → number
* short → number
* int → number
* long
  * if the value is in the interval (-2^53, 2^53) → number
  * else → special object that:
     * has `new Number(NaN)` set as a prototype
     * has `value` property set to the string representation of the Java long value
     * `valueOf()` returns `NaN`
     * `toString()` returns the string representation of the Java long value
* float → number
* double → number

JavaScript to Java numeric conversions:
* The default integer numeric conversion is number → int
* The default float numeric conversion is number → double
* Otherwise the developer has to specify the actual Java type via cast-like global functions:
  * byte(number) → byte
  * short(number) → short
  * float(number) → float
  * long(number) → long (in case the number literal fits JavaScript 2^53 limit)
  * long("number") → long (in case the number literal doesn't fit JavaScript 2^53 limit)


### NativeScript cast functions

You can resolve an overload method by explicitly stating the type of the arguments.

```Java
    package com.example;

    public class Formatter {
        public void print(byte value) {
            …
        }
	
        public void print(short value) { 
            …		
        }
	
        public void print(int value) { 
            …		
        }
	
        public void print(long value) { 
            …
        }

        public void print(float value) { 
            …
        }
	
        public void print(double value) { 
            …
        }

        public void print(char value) { 
            …
        }

        public void print(string value) { 
            …
        }
    }
```

The following sample shows how to call each method;

```JavaScript
    var fmt = new com.example.Formatter();

    fmt.print(byte(123));
    fmt.print(short(123));
    fmt.print(123);
    fmt.print(long(123));
    fmt.print(long("123"));
    fmt.print(float(123));
    fmt.print(double(123));
    fmt.print(char("A"));
    fmt.print("A");
```

### Known issues
* Currently NativeScript supports Android API 17 and Android Support Library r13 only (no 3rd party libraries)

### Troubleshooting

You can enable verbose logging with `enableVerboseLogging()` global function and disable it with `disableVerboseLogging()`.