An `EventSource` is an object that can trigger events. `EventHandlers` can be registered to them. Programmatically, they extend the `EventSource` prototype. `Model`, `ModelLeaf` and `Component` all extend `EventSource`.

`EventHandlers` are functions which are executed when an event is triggered. They are registered to EventSources. An `EventSource` keeps a list of all `EventHandlers` for an event of an `EventType`. When it triggers an event of `EventType`, it executes all `EventHandlers` registered to that `EventType`.

EventHandlers are registered on EventSources with the on()-method. 

As opposed to other languages, there are no EventListeners. These would be classes, extending an EventListener interface, forcing the definition of certain functions. These EventListeners would then be registered to an EventSource. Instead, Vizabi 

# API
`.on('eventType:path', eventHandler)`
`.off('eventType:path', eventHandler)`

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
