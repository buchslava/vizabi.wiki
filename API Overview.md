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

| option     | description                                                                                                | type     | default   |
|------------|------------------------------------------------------------------------------------------------------------|----------|-----------|
| state      | The state of the visualization to be shown                                                                 | object   | {}        |
| data       | Data reader and data source related information                                                            | object   | {}        |
| language   | Initial language                                                                                           | string   | ""        |
| ui_strings | Strings to be used in the visualization, with multi-language support                                       | object   | {}        |
| bind       | Object with callback functions to be called in certain events, such as "change:state" or "change:language" | object   | {}        |
| ready      | Callback function to be called when the visualization is fully rendered                                    | function | undefined |

#####Example

**state**
options = {
        state: {
            show: {
                geo: ['swe', 'nor','world'],
                'geo.category': ['country', 'planet']
            },
            timeRange: ["2000-2009"],
            time: 2007,
            indicator: ['lex', 'gdp', 'pop'],
            scale: ['linear', 'linear', 'linear'],
            unit: [1, 1000000, 1000]
        },
        data: {
            reader: 'local-json',
            path: '../../data-waffles/hello-world/{{LANGUAGE}}/response.json'
        },

        //language
        language: "en",
        ui_strings: {
            en: {
                "title": "Table Title",
                "timeslider/play": "Play",
                "timeslider/pause": "Pause"
            },
            pt: {
                "title": "Título da Tabela",
                "timeslider/play": "Iniciar",
                "timeslider/pause": "Parar"
            }
        },

        bind: {
            'change:state': function(state) {
                showState(state);
            },
            'change:query': function(query) {
                showQuery(query);
            }
        },

        ready: function() {
            console.log("Bubble Chart is ready!")
        }
    }

###Changing options after initialization

The Vizabi object contains a function called ```setOptions(<div selector>, <new options>)``` which allows you to change the options during run-time, after the tool has already been rendered. This might be specially useful if you want to set new configuration options based on external user interaction.

The new options with overwrite the current ones. Example:

```
var newOption = {
    state: {
        show: {
            geo: ['world'],
            'geo.category': ['planet']
        },
        time: 2000,
        indicator: ['lex', 'gdp', 'pop'],
        scale: ['linear', 'linear', 'linear'],
        unit: [1, 1000000, 1000]
    }
};
myVizabi.setOptions("#bubble-chart", newOption);
```

*Obs: currently, only state and language options are supported under setOptions*

***

##### [< Previous](https://github.com/Gapminder/vizabi/wiki/How-to-use-Vizabi) | [Next Page >](https://github.com/Gapminder/vizabi/wiki/Base,-Tools-and-Components)