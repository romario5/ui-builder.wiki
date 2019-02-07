Data gathering allows to collect data from the element and all nested elements or instances.
To gather data call `gatherData(compact)` method on any element:
``` JS
let data = inst.wrap.gatherData();
```
It can be useful when you want to submit form to the server. And no matter how many input fields your form has and how it nested - all data can be gathered using one line of code.

For example lets we have login form like this:
``` JS
UI.register({
    name: 'Login form',
    scheme: {
        wrap: {
            login: '@input [name = login; type = text]',
            pass: '@input [name = pass; type = password]',
            submitBtn: '@button [type = button]'
        }
    },
    onRender(inst) {
        // The output will be like {"login":"qwerty","pass":"123456"}
        console.log(inst.wrap.gatherData());
    }
});
```

The few important things you should know about gathering:
- To gather data from the element it (or child elements or instances) must have name attribute even if it not an input or textarea.
- Elements with child UI will retun array (only if children have name attribute).
- Gathering logic can be overridden using `onGather(inst, data, event)` event handler.

For example the input field can in the example above can be replaced with single instance inclusion that can be a kind of custom input field component:
``` JS
UI.register({
    name: 'Input',
    scheme: {
        wrap: {
            field: '@input'
        }
    },
    params: {
        name: ''
    },
    onRender(inst, params) {
        // Apply name attribute to the field.
        inst.field.attr('name', params.name);
    }
});
```
To provide your own logic of the data gathering for the instance you should use `onGather` event handler and prevent default gathering using `event.preventDefault()` method:
``` JS
onGather(inst, data, event) {
    event.preventDefault();
    data.value(inst.field.val());
}
```