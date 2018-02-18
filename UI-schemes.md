Each logical element can be presented as separate block. You may call it "component", "plugin" or something like that, but we will be name it as "UI schemes". Why schemes? The answer is simple: if we want to use our UI few times in different places - we need to store some scheme (or blueprint) of this UI.

UI schemes are registered just once. After registration any scheme can be used to build some interface, in another words - rendered. And it can be rendered as many time as you want in any place you want. Also it can be rendered automatically if you working with arrays/objects of data.

Example of UI sheme registration:
```
    UI.register({
        // UI name
        name : 'Main layout',
    
        // HTML
        scheme : {
            // Some structure here...
        },
    
        // CSS
        styles : {
            // Some styles here...
        },
    
        // Initialization.
        onrender : function(inst, params){
            // Some actions here...
        }
    });
```
In the example above we registered new UI with name "Main layout". After registration we can find it by this name. Next, the scheme property used to describe the html structure. Scheme property will be described in the next chapter. styles property is used for writing CSS rules for the our UI. Actually it's the same CSS syntax but in the JSON notation. And finally if we want to do some manipulations with our instances after UI rendering we add an onrender event handler - a function that will be called each time our UI is rendered. Also new instance will be passed as first argument to this function.

After registration we can render our UI in any place we want, storing a link to the newly created instance.

Example of UI usage:
```
var layout = UI('Main layout').renderTo('body');'Main layout').renderTo('body');I('Main layout').renderTo('body');
```
