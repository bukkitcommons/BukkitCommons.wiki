# BukkitCommons.java

[WIP]

***


# ListenerRegister.java
This class contains utils about Listener.

## registerListeners
registerListeners can fast register many listeners in one line.  
*It will register the listeners to all events handlerlist.*

### Demo
```Java
ListenerRegister.registerListeners(pluginMainclass, new ListenerA(), new ListenerB(), new ListenerC);
```


## unregisterListeners
unregisterLiseners can fast unregister many listeners in one line.
*It will unregister the listeners from all events handlerlist.*

### Demo
```Java
ListenerRegister.unregisterListeners(pluginMainclass, listenerA, listenerB, listenerC);
```


## getRegisterdListeners
getRegisterdListeners can get all registered listeners for plugin.

### Demo
```Java
ListenerRegister.getRegisteredListeners(pluginMainclass);
```
### Return
```Java
ArrayList<RegisteredListener>
```