The extensions are used to add some extra functionality to your element or instance.
Each extension has 3 standart events that must be handled: `apply`, `update`, `remove`.

The template of the extension:
``` JS
Extension.register('My extension', {
    onApply(ext) {
        let target = ext.target,
            params = ext.params;

        // Do something cool...    
    }
});
```

To apply extension use next line of code:
``` JS
inst.input.applyExtension('My extension', {myParam: 5});
```