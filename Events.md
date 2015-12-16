An `EventSource` is an object that can trigger events. `EventHandlers` can be registered to them. Programmatically, they extend the `EventSource` prototype. `Model`, `ModelLeaf` and `Component` all extend `EventSource`.

An `EventHandler` is a function which is executed when an event is triggered. It is registered to an EventSource. An `EventSource` keeps a list of all `EventHandlers` for an event of an `EventType`. When it triggers an event of `EventType`, it executes every `EventHandler` registered to that `EventType`.

An `EventHandler` is registered to an `EventSource` with the on()-method. 
An `EventHandler` is deregistered from an `EventSource` with the off()-method. 

Vizabi does not feature EventListeners. Instead, Vizabi skips the Listener part and directly registers EventHandlers instead of EventListeners to the EventSource. This means that any object can register EventHandlers on an Eventsource. In other words, any object can be an EventListener, listen for events by registering a handler, without explicitly it as such.

(An EventListener would be a class extending an EventListener interface, forcing the definition of certain EventHandlers. These EventListeners would then be registered to an EventSource, which triggers the specific EventHandlers when an Event is triggered).

# API
`.on('eventType[:path]', eventHandler)`

`.off('eventType[:path]', eventHandler)`

## paths
Path are used to register and deregister events in the ModelTree. A path describes the route from one Model to a descendant Model or ModelLeaf. The following statements are semantically the same:

`this.model.state.marker.axis_x.max.on('change', handleMaxChange);`

`this.model.on('change:state.marker.axis_x.max', handleMaxchange);`

The latter syntax is necessary when defining eventHandlers in the init() of a component, when the ComponentModel has not been initialized. In this case it would not be possible to descent down the ModelTree yet and thus path has to be defined in the latter syntax.

    this.model_binds = { 
        'change:state.marker.axis_x.max': handleMaxChange
    }

This model_binds object is passed to the this.model.on() method later in the Component.init(), after the ComponentModel has been initialized.

# Types of events

## DefaultEvent

## ChangeEvent
ChangeEvents are fired by `Model`s and `ModelLeaf`s that have changed. The change-event propagates up in the ModelTree.
Since EventHandlers are registered to the actual object, if the object changes or is discarded, the registered EventHandlers will be lost too. This happens for example in the marker.color.palette where a palette sometimes is an array (i.e. ModelLeaf) an sometimes an object (i.e. Model). When switching, the object is replaced and thus the previous handlers are lost.

### Persistency of ChangeEvent
Most actions will trigger persistent changes. The exceptions, triggering non-persistent changes, are:

- time.value changes when dragging the Timeslider
- any value affected when dragging the SimpleSlider
- entities.highlight changes
- marker.size.min and marker.size.max when dragging in the bubblesize component

A persistent change signifies both that the change is not temporary. At the moment the distinction is mainly made so that the URL is only updated when a persistent change happens. This prevents 100's of expensive url-updates when dragging a slider or hovering over markers. 
Properties that feature persistent changes (at the moment all but entities.highlight) can be loaded through a persistent url.
