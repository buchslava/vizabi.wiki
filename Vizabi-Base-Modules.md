Vizabi base contains set of key modules that are forming Vizabi's design. We go through each of them briefly in here.

####Class
Class module handles the way Vizabi makes use of inheritance. This module is the AMD version ofJohn Resig's inheritance snippet which is under MIT license. 


Class modules acts as the base class that Vizabi ```components```, ```tools``` and ```data manager``` modules extend.

####Core
Core module is an extension of [class](#class) module that instantiates the [tool](#tool) that you defined in [vizabi constructor](https://github.com/Gapminder/vizabi/wiki/API-Overview#options), sets the [options](https://github.com/Gapminder/vizabi/wiki/API-Overview#options) and bind the events that you have passed in the options. It also keeps an object containing all [tools](#tool) that are created.

```js
var core = Class.extend({
        init: function() {
          // initialization of core    
        },
        start: function() {
          // starting tools
        }, 
        ...
    });
```
####Component
Component module is an extension of [class](#class) module and plays an important role. It has a render function that ensures that the loading of a component is done after the its templates are loaded. It also handles [localization](#localization) functionalities within a component. 

```js
var Component = Class.extend({
        init: function(parent, options) {
           // initialization of components
        },
        render: function(callback) {
          // render component
        },
        loadTemplate: function() {
         // load templates
         },
        getUIString: function(string) {
           // get translation strings
        },
        ...
});
```
####Tool
Tool module is an extension of [component](#component) module. Tool module has a profile that is used for its [layout](#layout), a tool-model module that keeps tool options, a render function and load function to load data.
```js
var Tool = Component.extend({
        init: function(parent, options) {
            // initialization of tool
        },
        render: function() {
            // rendering tool
        },
        load: function(events) {
            // loading tool
        },
        ...
});
```

####Events
Events is a singleton module that handles Vizabi events. You can bind and unbind function to trigger different events in Vizabi.


####Layout

Layout modules handles the styling of vizabi to enable responsiveness and a better user experience. Layout defines three different screen sizes, namely small, medium and large and sets the right styling for each.


####Model
Model module is an extension of [class](#class) module in which options are stored. Model includes getter and setter methods for each attribute in options. Model also has a loads data function that is mainly used by Vizabi components to load data.


####Tool-model
Tool-model is an extension of the [model](#model) specifically used within [tools](#tool) to get and set state and data of a tool.


####Hooks
Hooks are these models that connect to a piece of data and They have these special attributes ```use ``` and  ```value ```, which vizabi uses to understand what is being linked to what.

####Data
Data is an extension of [class](#class) modules that loads data by calling Vizabi data readers and performs basic query caching to avoid unnecessary reloading of the data that is already loaded.


####Reader
Reader is the base class for all type of client/server side data readers in Vizabi. Functions such as ```read``` and ```filter``` are common amongst all types of reader, therefore they are in the base reader class.

####Util
Util is a singleton module that provides a set of toolkit functions.


***

##### [< Previous](https://github.com/Gapminder/vizabi/wiki/Vizabi-Options) | [Next Page >](https://github.com/Gapminder/vizabi/wiki/How-to-create-a-Vizabi-tool)