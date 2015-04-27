In the previous page, it was explained how to start Vizabi in a simple HTML page.

The options is the third and optional parameter in Vizabi initialization function:

```js
var myBubbleChart = new Vizabi("bubble-chart", "#bubble-chart", {
   state: { ... },
   data: { ... },
   language: { ... },
   ui: {...},
   bind: { ... }
});
```



#####State

The **state** is one of the options object. It defines different properties of the features that will be applied and displayed in the tool. Each tool may have some specific characteristics for their states, but in general, they look like the following example:

```js
state: {
    entities: {
       show: {
          dim: 'geo',
          filter: {
             'geo.category': ['country'],
             'geo.region': ['*']
          }
       },
    },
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
   }
}
```

The example above dictates that Vizabi should show all countries between 2001 and 2009, with the years 1990-2012, and labels of the tool will be name of entities with 'geo' as their dimension (We will discuss dimensions, hooks such as labels and etc later in more details).  


#####Language
Here you can set the language in which the labels will be shown in the tool and also configure specific strings to the language (optional): 

```js
language:{
   id: "en",
   strings: {
      en: {
         "title": "Bubble Chart Title",
         "buttons/expand": "Full screen",
         ...
      }
   }
}
```

Vizabi supports [ISO 639-1](http://en.wikipedia.org/wiki/ISO_639-1) convention for language names.

#####Data
You can also set path to the data that the tool will show in the options. Vizabi currently only supports JSON format. You can set the Vizabi local reader's name plus the path to the JSON data file:

```js
data: {
   reader: 'local-json',
   path: [path-to-data-file]
},
```

or from our servers (default, you may omit):

```js
data: {
   reader: 'waffle-server'
},
```

#####Events
Event listeners such as ```bind``` or ```ready``` can be set in the options:

```js
bind: {
   'ready': function() {
      console.log('Vizabi is ready!');
   },
   'change:state': function(evt, vals) {
      console.log(evt);
   },
}
```


#### List of all usually available options:

| option     | description                                                                                                | type     |
|------------|------------------------------------------------------------------------------------------------------------|----------|
| state      | The state of the visualization tool                                                                 | object   |
| data       | The data which visualization tool will show. It includes a data reader and a path to data file   | object   |
| language   | Object containing the id (Language ID to be used based on [ISO 639-1 standard](http://en.wikipedia.org/wiki/ISO_639-1 )) and strings for the language                                                                                         | string   |
| ui | UI options                                       | object   |
| bind       | Callback functions for certain events such as ```change:state``` or ```change:language``` | object   |
| hooks       | Hooks are models that have the special ability to connect a piece of data to a certain component in a tool  | object   |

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

---

##Change options after initialization

The Vizabi object contains a function called ```setOptions(<new options>)``` which allows you to change the options during run-time, after the tool has already been rendered. This might be specially useful if you want to set new configuration options based on external user interaction. Vizabi always overwrites the new options with the current ones:

```js
var newOption = {
    state: {
        entities: {
           show: {
               'geo': ['world'],
               'geo.category': ['planet']
           }
        }
    }
};
myVizabi.setOptions(newOption);
```

***

##### [< Previous](https://github.com/Gapminder/vizabi/wiki/How-to-use-Vizabi) | [Next Page >](https://github.com/Gapminder/vizabi/wiki/Vizabi-Base-Modules)