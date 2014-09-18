In the previous page, it was explained how to start vizabi in a simple HTML page. There are, however, several options you should take into account.

###Options

The options is the third parameter in Vizabi initialization function:

```js
var myBubbleChart = new Vizabi("bubble-chart", "#bubble-chart", {
   state: { ... },
   data: { ... },
   language: 'en',
   bind: { ... },
   ready: function() { ... }
});
```
The Vizabi object contains a function called ```setOptions(<div selector>, <new options>)``` which allows you to change the options during run-time, after the tool has already been rendered. This might be specially useful if you want to set new configuration options based on external user interaction. Vizabi always overwrites the new options with the current ones:

```js
var newOption = {
    state: {
        show: {
            'geo': ['world'],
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

#### List of all available options:

| option     | description                                                                                                | type     | default   |
|------------|------------------------------------------------------------------------------------------------------------|----------|-----------|
| state      | The state of the visualization tool                                                                 | object   | {}        |
| data       | The data which visualization tool will show. It includes a data reader and a path to data file   | object   | {}        |
| language   |Localization Language ID to be used based on [ISO 639-1 standard](http://en.wikipedia.org/wiki/ISO_639-1 )                                                                                         | string   | ""        |
| ui_strings | Localization strings to be used in the visualization, with multi-language support                                       | object   | {}        |
| bind       | Callback functions for certain events such as ```change:state``` or ```change:language``` | object   | {}        |
| ready      | Callback function for when the visualization tool and all its components are rendered                                    | function | undefined |

####Example

```js
options = {
    state: {
        show: {
            'geo': ['swe', 'nor','world'],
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
```



*Note: currently, only state and language options are supported in setOptions method*

***

##### [< Previous](https://github.com/Gapminder/vizabi/wiki/How-to-use-Vizabi) | [Next Page >](https://github.com/Gapminder/vizabi/wiki/Base,-Tools-and-Components)