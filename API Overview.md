In the previous page, it was explained how to start vizabi in a simple HTML page. There are, however, several options you should take into account.

###Options

The options is the third parameter in Vizabi initialization function:

```
var myBubbleChart = new Vizabi("bubble-chart", "#bubble-chart", {
   state: { ... },
   data: { ... },
   language: 'en',
   bind: { ... },
   ready: function() { ... }
});
```

The following options are available:

| option     | description                                                                                                | type     | default   | example |
|------------|------------------------------------------------------------------------------------------------------------|----------|-----------|---------|
| state      | The state of the visualization to be shown                                                                 | object   | {}        |         |
| data       | Data reader and data source related information                                                            | object   | {}        |         |
| language   | Initial language                                                                                           | string   | ""        |         |
| ui_strings | Strings to be used in the visualization, with multi-language support                                       | object   | {}        |         |
| bind       | Object with callback functions to be called in certain events, such as "change:state" or "change:language" | object   | {}        |         |
| ready      | Callback function to be called when the visualization is fully rendered                                    | function | undefined |         |
***

##### [< Previous](https://github.com/Gapminder/vizabi/wiki/How-to-use-Vizabi) | [Next Page >](https://github.com/Gapminder/vizabi/wiki/Base,-Tools-and-Components)