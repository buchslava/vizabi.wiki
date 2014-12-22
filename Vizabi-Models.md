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
    },
    data: { ... }, 
    language: 'en',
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
|-- data (dataModel)
|-- language (languageModel)
|-- ui (Model)
|-- bind (Model)
```

To make sense of the above tree, you should know that the reason ```bind``` and ```ui``` are mentioned as ```models``` is because in case there is no explicitly defined sub-model in ```src/model``` folder, vizabi considers it as the original model type. In any case, `toolModel` will always contain `state`, `data`, `language`, `ui` and `bind`, whether they are declared in the ```options``` or not. You can access sub-models and their properties from the ```model``` object just like any other Javascript object literal. For example, to know the value in the ```time model``` one can write ``this.model.state.time.value```.


### Passing models to components
