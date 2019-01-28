Interfaces are used to ensure that UI instances are completely satisfy requirements of where they are used.
For example all form inputs (text input, checkbox or select) that realized using single UI have necessary set of methods such as `val(value)` of `focus()`.

To define interface use next syntax:
``` JS
Interface.register('Input field', [
    'val(value)',
    'focus()',
    'blur()'
]);
```

In the example above a new interface with name "Input field" was created. The first parameter is the name of the interface and the secont contains an array with methods signatures that UI instance must contain to implement this interface.

There is no need to define explicitly that UI implements some interface - it will be done automatically.
To check that UI instance implements some interface, call `isImplementationOf(interfaceName)` method on the UI or its instance:
``` JS
let inst = UI('Advanced input').render();
// Checking that instance implements some interface.
console.log(inst.isImplementationOf('Input field');
```

Also interfaces can be used as dependencies for the UI scheme elements.
In the example below the `login` and `pass` elements must implement `Input field` interface.
If any element don't have necessary methods the exception will be thrown with corresponding error message.
This will be works only with inclusions or child UI.
``` JS
UI.register({
    name: 'Login form',

    scheme: {
        wrap: {
            login: '<<< Advanced input {type = text}',
            pass: '<<< Advanced input {type = password}',
            submitBtn: '@button [type = submit] (text = Sign In)'
        }
    },

    dependencies: {
        login: 'Input field',
        pass: 'Input field'
    }
});
```

**IMPORTANT!** Interfaces checking will works only if development mode is enabled. Otherwise no checks will be done in order to improve performance. To disable development mode use next line of code: `UI.enableDevMode(false)`.