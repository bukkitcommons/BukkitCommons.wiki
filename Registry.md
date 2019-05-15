The Registry is intended to simply registry.

## registerListeners
registerListeners can fast register many listeners in one line.  
*It will register the listeners to all events handlerlist.*

### Demo
```Java
Registry.registerListeners(pluginMainclass, new ListenerA(), new ListenerB(), new ListenerC);
```


## unregisterListeners
unregisterLiseners can fast unregister many listeners in one line.
*It will unregister the listeners from all events handlerlist.*

### Demo
```Java
Registry.unregisterListeners(pluginMainclass, listenerA, listenerB, listenerC);
```


## getRegisterdListeners
getRegisterdListeners can get all registered listeners for plugin.

### Demo
```Java
ArrayList<RegisteredListener> registeredListeners = Registry.getRegisteredListeners(pluginMainclass);
```