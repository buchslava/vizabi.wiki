In the previous page, it was explained how to start vizabi in a simple HTML page. There are, however, several options you should take into account.

###Options

The options is the third parameter in Vizabi initialization function:

```js
var myBubbleChart = new Vizabi("bubble-chart", "#bubble-chart", {
   state: { ... },
   data: { ... },
   language: 'en',
   time: {...},
   hooks: {...},
   bind: { ... }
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
| hooks       | Hooks are models that have the special ability to connect a piece of data to a certain component in a tool  | object   | {}        |

####Example

```js
    var options = {
        state: url.state || {
            entities: {
                show: {
                    dim: 'geo',
                    filter: {
                        'geo.category': ['country'],
                        'geo.region': ['*']
                    }
                },
                select: ['swe', 'nor', 'fin', 'bra', 'usa', 'chn', 'jpn', 'zaf', 'ind', 'ago'],
                hover: ['swe'],
                entity_picker: {
                    visible: true
                }
            },
            scale: ['linear', 'linear', 'sqrt'],
            unit: [1, 1000000000, 1000],
            size: 50,
            time: {
                start: 1990,
                end: 2012,
                value: 1990,
                step: 1,
                speed: 300
            },


            row: {
                label: {
                    use: "property",
                    value: "geo.name"
                }
            },
        },


        //data properties
        data: {
            reader: 'local-json',
            path: '../../data-waffles/examples/{{LANGUAGE}}/basic-indicators.json'
        },

        //language properties
        language: url.lang || {
            id: "en",
            strings: {
                // English 
                en: {"text_id_en_1": "text_value_in_pt", ...},
                // Portuguese
                pt: {"text_id_pt_1": "text_value_in_pt", ...}
            }
        },

        bind: {
            'ready': function() {
                parseURL();
            },
            'change:state': function(evt, vals) {
                showState(vals.state);
            },
            'change:language': function(evt, vals) {
                setLanguage(vals);
            }
        }
```


###Changing options after initialization

While tools accept options during their initialization phase, you can change them dynamically after that via ```setOptions``` method:

```js
    myVizabi = new Vizabi("_examples/entity-picker", "#entity-picker", options);
    myVizabi.setOptions(options);
```

***

##### [< Previous](https://github.com/Gapminder/vizabi/wiki/How-to-use-Vizabi) | [Next Page >](https://github.com/Gapminder/vizabi/wiki/Vizabi-Base-Modules)