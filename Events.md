# API
.on('type:path', function)

# Types of events

## DefaultEvent

## ChangeEvent

### Persistency of ChangeEvent
Most actions will trigger persistent changes. The exceptions, triggering non-persistent changes, are:

- time.value changes when dragging the Timeslider
- any value affected when dragging the SimpleSlider
- entities.highlight changes
- marker.size.min and marker.size.max when dragging in the bubblesize component

A persistent change signifies both that the change is not temporary. At the moment the distinction is mainly made so that the URL is only updated when a persistent change happens. This prevents 100's of expensive url-updates when dragging a slider or hovering over markers. 
Properties that feature persistent changes (at the moment all but entities.highlight) can be loaded through a persistent url.
