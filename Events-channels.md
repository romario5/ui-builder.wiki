Events channels are used to link few UI thogether and communicate through events dispatching.
To create channel use next syntax:

``` JS 
// Using EventsChannel constructor from the global (window) context.
let channel = new EventsChannel('products');

// Or using EventsChannel from the global UI object.
let channel = new UI.EventsChannel('products');
```

Any UI can retrieve channel using static `getByName(name)` method:
``` JS
let channel = EventsChannel.getByName('products');
```

To trigger event of handle it use common methods: `triggerEvent(eventName, ...args)` and `on(eventName, handler)`:
``` JS
// Product form.
ajax.send(response => channel.triggerEvent('update', response));

// Products list subscribes to product changes to update 
// corresponding list item with new data.
channel.on('update', data => list.addNewProduct(data));
```

**IMPORTANT!** No matter what will be first: channel creation or getting by name, anywhere the result will be trigger and handles events from one channel, so just don't care about this.