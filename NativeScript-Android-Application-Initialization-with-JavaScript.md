Every NativeScript app starts with the `init` method of the global `app` object. 

```JavaScript
var MainActivity = com.tns.NativeScriptActivity.extends({});

app.init({
    getActivity: function(intent) {
        if (intent.getAction() == android.content.Intent.ACTION_MAIN) {
            // returns activity class
            return MainActivity;
        } else {
            fail("Can't create activity. Unknown action");
        }
    }
});
```

This method accepts single argument which should be an implementation object for the `com.tns.NativeScriptApplication` class that derives from `android.app.Application`. The implementation object should provide a `getActivity` method. NativeScript will call this method with `intent` argument of type `android.content.Intent` and the method must return the class of the activity to be created.

Here is the code for simple yet fully functional activity.


```JavaScript
var MainActivity = com.tns.NativeScriptActivity.extends({
    onCreate: function() {
        this.super.onCreate(null);

        var layout = new android.widget.LinearLayout(this);
        layout.setOrientation(android.widget.LinearLayout.VERTICAL); 
        this.setContentView(layout);

        var button = new android.widget.Button(this);
        button.setText("Tap me");
        layout.addView(button);

        var count = 0;

        button.setOnClickListener(new android.view.View.OnClickListener({
            onClick: function() {
                button.setText("Count = " + (++count));
            }
        }));
    }
});
```

Here is the full source code of a simple NativeScript app.


```JavaScript
var MainActivity = com.tns.NativeScriptActivity.extends({
    onCreate: function() {
        this.super.onCreate(null);

        var layout = new android.widget.LinearLayout(this);
        layout.setOrientation(android.widget.LinearLayout.VERTICAL); 
        this.setContentView(layout);

        var button = new android.widget.Button(this);
        button.setText("Tap me");
        layout.addView(button);

        var count = 0;

        button.setOnClickListener(new android.view.View.OnClickListener({
            onClick: function() {
                button.setText("Count = " + (++count));
            }
        }));
    }
});
                
app.init({
    getActivity: function(intent) {
        if (intent.getAction() == android.content.Intent.ACTION_MAIN) {
            // returns activity class
            return MainActivity;
        } else {
            fail("Can't create activity. Unknown action");
        }
    }
});
```

The next example shows how to start another activity.

```JavaScript
var MainActivity = com.tns.NativeScriptActivity.extends({
    onCreate: function() {
        this.super.onCreate(null);

        var layout = new android.widget.LinearLayout(this);
        layout.setOrientation(android.widget.LinearLayout.VERTICAL); 
        this.setContentView(layout);

        var button = new android.widget.Button(this);
        button.setText("Tap me");
        layout.addView(button);

        var count = 0;

        button.setOnClickListener(new android.view.View.OnClickListener({
            onClick: function() {
                button.setText("Count = " + (++count));
            }
        }));
        
        var btnDemoActivity = new android.widget.Button(this);
        btnDemoActivity.setText("Open Demo Activity");
        layout.addView(btnDemoActivity);
        
        var currentActivity = this;
        
        btnDemoActivity.setOnClickListener(new android.view.View.OnClickListener({
            onClick: function() {
                var intent = new android.content.Intent(currentActivity, com.tns.NativeScriptActivity.class);
                intent.putExtra("DemoActivity", 0);
                currentActivity.startActivity(intent); 
            }
        }));
    }
});
                    
var DemoActivity = com.tns.NativeScriptActivity.extends({
    onCreate: function() {
        this.super.onCreate(null);

        var layout = new android.widget.LinearLayout(this);
        layout.setOrientation(android.widget.LinearLayout.VERTICAL); 
        this.setContentView(layout);

        var btnClose = new android.widget.Button(this);
        btnClose.setText("Close");
        layout.addView(btnClose);

        var currentActivity = this;

        btnClose.setOnClickListener(new android.view.View.OnClickListener({
            onClick: function() {
                currentActivity.finish();
            }
        }));
    }
});

app.init({
    getActivity: function(intent) {
        if (intent.hasExtra("DemoActivity")) {
			return DemoActivity;
        } else if (intent.getAction() == android.content.Intent.ACTION_MAIN) {
            return MainActivity;
        } else {
            fail("Can't create activity. Unknown action");
        }
    }
});
```