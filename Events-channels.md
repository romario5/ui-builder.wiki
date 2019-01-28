Events channels are used to link few UI thogether and communicate through events dispatching.
To create or get existing channel use next syntax:

``` JS 
// Using EventsChannel function from the global (window) context or from the 
// global UI object.
let channel = EventsChannel('products');
```

To trigger event of handle it use common methods: `triggerEvent(eventName, ...args)` and `on(eventName, handler)`:
``` JS
// Product form.
ajax.send(response => channel.triggerEvent('update', response));

// Products list subscribes to product changes to update 
// corresponding list item with new data.
channel.on('update', data => list.updateProduct(data));
```

**IMPORTANT!** No matter where channel will be created - all instances will reference to the single channel.