# Execution description

The server connects to the UI using the `socket.io` library. Before building or changing the UI, you have to use the correct IP address of the server in `src/index.js`

The state of the server is always written to `/server/serverState.json`, so if the server needs to restart or shuts down, it reloads in the correct state, preventing unwanted behaviors.

On server startup, all the listeners in `/listener.js` are set and behave accordingly. Implementing a custom listener is not needed until making custom UI-components.

When an event is triggered by the UI, listeners update values and write them to the serverState.json file; and then the corresponding reducer is called, which job is to do some action using the GPIO pins, the MCP_23017 module or the ModBusRTU Driver.

A reducer is the only thing to implement in order for a new button or UI-component to actually have an effect. Reducers live in `/reducer.js`. To add functionality to your UI-component, simply add a case statement to the current list followed by your components chosen "item_name" (see [front end implementation](Front End)).

In the scope of the reducer, you have access to the `value` argument, which is just the value sent by the UI-component (e.g. a Button (which default mode is toggle) will alternatively send `true` and `false`). Note that if you don't implement any listener, you will of course have a useless UI-component, but the value of that component will still be stored in the serverState and loaded at each server restart even if you delete the component afterwards.

you can use the global mcp_api to talk with the MCP_23017, or the MODBUS_api to add requests on the MODBUS STACK. (work in progress)