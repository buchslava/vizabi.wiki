A bunch of recent changes were merged to the develop branch on Github. Consider this before merging the branch to your existing fork. Even though there are various changes applied in base classes, it is only covered here basic things that cause a direct change in the way specific tools and components are developed.

# 1. CSS extra conventions
This was already in develop, but it was never written anywhere. All vizabi classes must start with the prefix "vzb". Also, let's not use IDs. This is a follow-up to [this issue](https://github.com/Gapminder/vizabi/issues/7). Also, I'm using a simple naming convention for common Sass variables, as you can see in the comments on the file [src/assets/style/common.scss](https://github.com/Gapminder/vizabi/blob/develop/src/assets/style/_common.scss).

# 2. Say welcome to vizabi models
Before, all information would ultimately live in a single model called `toolModel`, which was a "global" one. This `toolModel` was passed to every component, which would then access anything inside that model. So a timeslider component could potentially access data. **This was not correct and is now changed**.

**Now,** each plain object in the `options` object passed as a parameter to vizabi becomes a submodel of `toolModel`, which might have other submodels as well. For example:
```javascript
var myVizabi = new Vizabi("_gapminder/line-chart", "#line-chart", {
    state: {
       show: {
          geo: ['swe', 'nor']
       },
       time: {
          value: 1999
       },
       time_alt: {
          value: 2000
       },
       whatever: { ... }
    },
    another: { ... }
    data: { ... }
});
```
The options above will create the following models tree:
```
toolModel (toolModel)
|-- state (Model)
|   |-- show (Model)
|   |-- time (timeModel)
|   |-- time_alt (timeModel)
|   +-- whatever (Model)
|-- another (Model)
|-- data (dataModel)
|-- language (languageModel)
|-- ui (Model)
+-- bind (Model)
```

A few points to be considered
* The reasons for models are: we had to handle events in a consistent way, and we had to validate them. A plain object wouldn't do.
* `toolModel` will always contain AT LEAST `state`, `data`, `language`, `ui` and `bind`, whether you declare them in options or not.
* This is done automatically. You don't have to instantiate models yourself if you're developing a tool or component.
* You can access submodels and their properties in a very readable way. For example, at a tool level, you might do this ``this.model.state.time.value```
* The word "model" here is not always or limited to the traditional concept in MVC architectures.

## 2.1 Model types and naming convention
You might have noticed in the example above that `time` and `language` are listed as `timeModel` and `languageModel`, but `show` and `whatever` are listed as `Model`. This happens because Vizabi tries to instantiate the model according to files existing in the folder [`src/models`](https://github.com/Gapminder/vizabi/tree/develop/src/models). If there is a file with the same name (as in `src/models/time.js`), it will use that model class instead of the default Model (in `src/base/model.js`). If the file doesn't exist, Model will work fine.

You might also have noticed that `time_alt` is also a `timeModel`. This happens because we use a basic naming convention for inferring model types, which is `<type>_`. So, everything starting with `time_` will be timeModel because `src/models/time.js` exists. The same goes with all other model types (existing or the ones you create).

## 2.2 Hooking models to components
Hooking models and components together is quite simple. At tool level, just pass the model to be hooked to the component as a string in an array and it will be correctly instantiated and passed to the component:

```javascript
var MyTool = Tool.extend({
   ...
   init: function(config, options) {
       ...
       //instantiating components
       this.components = [{
           component: '_gapminder/timeslider',
           placeholder: '.vzb-tool-timeslider-1', //div to render
           model: ["state.time"] //model(s) to be hooked to the component
       }];
       ...
   }
});
```

Components might be hooked to none, one or multiple models. Check all these tools as examples:

1. One timeslider without any model: [CODE](https://github.com/Gapminder/vizabi/blob/develop/src/tools/_examples-model/one-ts-no-model/one-ts-no-model.js) | [LIVE](http://static.gapminder.org/vizabi/develop/preview_pages/_examples-model/one-ts-no-model.html)
2. One timeslider, one model: [CODE](https://github.com/Gapminder/vizabi/blob/develop/src/tools/_examples-model/one-ts-one-model/one-ts-one-model.js) | [LIVE](http://static.gapminder.org/vizabi/develop/preview_pages/_examples-model/one-ts-one-model.html)
3. Two timesliders, the same model: [CODE](https://github.com/Gapminder/vizabi/blob/develop/src/tools/_examples-model/two-ts-one-model/two-ts-one-model.js) | [LIVE](http://static.gapminder.org/vizabi/develop/preview_pages/_examples-model/two-ts-one-model.html)
4. Two timesliders, two different models: [CODE](https://github.com/Gapminder/vizabi/blob/develop/src/tools/_examples-model/two-ts-two-models/two-ts-two-model.js) | [LIVE](http://static.gapminder.org/vizabi/develop/preview_pages/_examples-model/two-ts-two-model.html)

## 2.3 New model types
You might just want to use Model for your models with your own names (using Model class as fallback). However, if you want to **create your own model type** entirely (e.g. `whateverModel`), just create a new file under `src/models` with the correct name (e.g.: `src/models/whatever.js`). You can see [`src/models/time.js`](https://github.com/Gapminder/vizabi/blob/develop/src/models/time.js) for inspiration.

## 2.4 Using the model in components
If you pass just one model to a component, it will be available as `this.model`. For example:
In [`tools/_examples-model/one-ts-one-model/one-ts-one-model.js`](https://github.com/Gapminder/vizabi/blob/develop/src/tools/_examples-model/one-ts-one-model/one-ts-one-model.js):
```javascript
this.components = [{
    component: '_gapminder/timeslider',
    placeholder: '.vzb-tool-timeslider-1', //div to render
    model: ["state.time"]
}];
```
In [`components/_gapminder/timeslider.js`](https://github.com/Gapminder/vizabi/blob/develop/src/components/_gapminder/timeslider/timeslider.js):
```javascript
var value = this.model.value
```

However, if I pass more models ```["state.time", "data", "whatever"]```, they will be available in an object at component level. So, to access the value in time, I would have to do  ```this.model.time.value``` in the component. [Check the bar-chart example for that](https://github.com/Gapminder/vizabi/blob/develop/src/tools/_examples/bar-chart/bar-chart.js). 

## 2.5 Setting and Getting values
Setting and getting values is simple. Just access the property as if everything is a plain object:
```javascript
var value = this.model.state.show.geo; //getting 
this.model.state.show.geo = ['swe', 'nor'] //setting
```

# 3. Events go local
Previously, events were triggered and caught globally. [This was an issue raised here](https://github.com/Gapminder/vizabi/issues/18). Now they are local, meaning each model, component or tool would have its own events. But a developer doesn't have to worry too much about it, because it is all done automatically and, to the outside world, not much changes, except that it is now more powerful. From the outside page (HTML), you can bind functions to very specific events such as ```change:state:show:time``` to catch changes in the time model, or ```change:state:show:time:value``` to catch changes of only that specific value. Check how various events are caught here: https://github.com/Gapminder/vizabi/blob/develop/preview_pages/_examples/pop-slider.html#L97.

We can also see _multiple instances_ on the same page on this JSFiddle: http://jsfiddle.net/2uwdkymL/

## 3.1 Loading events are important to know
If a loading event is dispatched internally, the view will not be updated. This happens because we need to fetch data and freeze the view in order to avoid multiple screen flickering.

# 4. Validation is here as well!
Validation happens in multiple levels. After setting new values for a model, validation occurs. By default, models don't have any validation. However, some specific models such as timeModel do. Check the validate method in https://github.com/Gapminder/vizabi/blob/develop/src/models/time.js .

After all submodels are validated, the tool model is validated. This is probably the most important part of validation, and it's a bit different. We implement tool model validation at the specific tool file, in a method called ```toolModelValidation```. The name is important. For example, for bar-chart: 
https://github.com/Gapminder/vizabi/blob/develop/src/tools/_examples/bar-chart/bar-chart.js#L41

Usually, ```toolModelValidation``` should be used to validate properties between submodels. So, if the time.start can't be lower than the available data, this validation rule should be written there.

# 5. Other minor changes

* The parameters for the init method in tool have changed. Usually we don't even have to deal with it at this level, but we have to receive them correctly. _Internally, options and configuration are now separate things_. Now it's:
```javascript
init: function(config, options) {
   ...
}
```
see here https://github.com/Gapminder/vizabi/blob/develop/src/tools/_examples/bar-chart/bar-chart.js:
* `getQuery` receives a model as a parameter. see here https://github.com/Gapminder/vizabi/blob/develop/src/tools/_examples/bar-chart/bar-chart.js:
* components are defined in the array `this.components` (this.addComponent is deprecated). See here https://github.com/Gapminder/vizabi/blob/develop/src/tools/_examples/bar-chart/bar-chart.js:
* Let's use [lodash](https://lodash.com/) instead of underscore.
* UI options may be sent via `ui`. At the moment, they are global, but this will change soon.

# Quick Summary
1. Objects in options generate models. You may use the names you wish, but beware of the naming conventions for inferring certain types.
2. These models will always be instantiated by toolModel: `state`,`data`,`language`,`ui`,`bind`
3. Bind models to components in tool, with ```model: ['state.time', 'data', ...]```
4. Access only available models at component level

# Other notes
* Feel free to post issues
* Feel free to share your experience with the changes
* These changes do not include all improvements (specially not all that will happen soon in timeslider)
* I might have forgotten to include things here, but check the examples!!! All are up to date except for bubble-chart. I will communicate if I find major things missing.
* I hope you enjoy the changes and have an easy transition