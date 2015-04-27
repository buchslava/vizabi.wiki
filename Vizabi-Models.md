### Models

In Vizabi, each plain attribute object in the `options` object passed as a parameter to vizabi becomes a *sub-model* of `toolModel`:

```javascript
var myVizabi = new Vizabi("_gapminder/a-gapminder-component", "#gapminder-component", {
    state: {
       entities: {
          show: {
             dim: 'geo',
             filter: ['geo.category']
          },
       }
       time: {
          value: 1999
       },
       time_alternative: {
          value: 2000
       },
       marker: {
          use: "indicator",
          value: "pop"
       }
    },
    data: { ... }, 
    language: { ... },
    ui: {...},
    bind: {...}
});
```
The above ```options``` object will create the following model tree: 
```
toolModel (toolModel)
|-- state (Model)
|   |-- entities (Model)
|   |-- time (timeModel)
|   |-- time_alternative (timeModel)
|   |-- marker (Model)
|-- data (dataModel)
|-- language (languageModel)
|-- ui (Model)
|-- bind (Model)
```

To make sense of the above tree, you should know that the reason ```bind``` and ```ui``` are mentioned as ```models``` is because in case there is no explicitly defined sub-model in ```src/model``` folder, vizabi considers it as the original model type. In any case, `toolModel` will always contain `state`, `data`, `language`, `ui` and `bind`, whether they are declared in the ```options``` or not. You can access sub-models and their properties from the ```model``` object just like any other Javascript object literal. For example, to know the value in the ```time model``` one can write ``this.model.state.time.value```.


### Models: types and extending
Vizabi already comes with a set of models that you can find under ```src/models/```. For example, ```data``` model handles operations such reading files with readers and ```entities``` model takes care of all the entities that exist in data or needs to shown, hidden and etc. 

In order to create your own model, you need to create ```your-model.js``` under ```src/models/```. After extending base model in your class and creating an ```init``` function, you are good to go. In your ```init``` function, you need to define default attributes of your model and call  the init function of the base model after that:

```js
define([
    'lodash',
    'base/model'
], function(_, Model) {

    var MyNewModel = Model.extend({
        init: function(values, parent, bind) {

            // Here you set your default attributes
            values = _.extend({
                'attr_first': 'default_value_first',
                'attr_second': 'default_value_second',
                ...
            }, values);

            this._super(values, parent, bind);
        }

    });

    return MyNewModel;
});
```

### Passing and Using models
As discussed earlier, when adding components in a tool or a sub-component in a component, we push components in the ```this.components``` array. To pass and use a model in a (sub)component, ```model``` array is passed as an attribute of each ```component``` object:

```js
this.components = [{
    component: '_gapminder/a-gapminder-component',
    placeholder: '.vzb-tool-placeholder',
    model: ["state.time", "state.time_alternative", "state.lines"]
}];
```

In the (sub)component, we name the passed models locally with the order. Here is how it is done:

```js
init: function() {
   ...
   this.model_expects = [{
                name: "time",
                type: "time"
            }, {
                name: "time2",
                type: "time"
            }, {
                name: "lines",
                type: "model"
            }];
   ...
}
```
In order to get or set values of the models at a (sub)component level, we access the values from ```this.model``` object:

```js
var my_data_value = this.model.myData.value,
    my_time_value = this.model.time.value;
```

***

##### [< Previous](https://github.com/Gapminder/vizabi/wiki/How-to-create-a-Vizabi-component) | [Next Page >](https://github.com/Gapminder/vizabi/wiki/Vizabi-Hooks)