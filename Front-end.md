# Customize interface

To start a interface customization session, run `npm start`. If all dependencies are set up correctly, a web browser should appear on `localhost:3000`.

Note at this points many parts of the interface are not interactive, because no back-end server is set up.

All the interface files are located in `/src`. To add/remove some components, go to `Pool.js` and start modifying the pool object. Current key value supported is the following:

parenthethis stand for optional:

```
pool = {
  "Category name": {
     items: {
        item_name: {
          type: "PushButton" | "Button" | "Display" | "AdjustButton" | "ToggleAdjustButton"
          //next parameters depend on type, see description below
          value,
          title,
          (inner)
          (min, max, modulo)
        }
     },
     (visibility): bool (deprecated),
     (toggleGroup): bool
     (name): string (used with toggleGroup to communicate with server)
  
}
```

Once the interface is setup, it's time to implement a reducer in the [backend](Back-end) to handle the event emitted by the browser, that the server currently not supports. In order for the (raspberry) server to recieve the events, you have to provide it's local IPv4 address in `/src/index.js`.

Now you can run the server on the raspberry or on any machine using `node server`