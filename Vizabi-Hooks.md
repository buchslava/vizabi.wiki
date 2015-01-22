### Creating and Accessing Hooks
Hooks are these models that connect to a piece of data and They have these special attributes ```use``` and ```value```, which Vizabi uses to understand what is being linked to what. They can also be set dynamically and after the setup, Vizabi adjusts itself to the new hooks. Hooks information can be set/found in the state like the following:

```javascript
var options = {
    state: {
        ...
        // a personalized model 
        myPersonalizedModel: {
            //the model's hooks
            hook1: {
                use: "property",
                value: "data-property-name"
            },
            hook2: {
                use: "indicator",
                value: "indicator-name"
            }
        }
    },
    ...
}
```

In order to use the values in hooks, you can access it on top of the model's object and filter it by property or indicator values and even more constraints such as ```time```:

```javascript
var label = this.model.myPersonalizedModel.hook1.getValue({ 'data-property-name: "property-value", time: "time-condition", ... });
```
###Example: Bubble chart hooks
To clear things a bit more, we will show marker hooks from our bubble-chart tool:
```js
marker: {
    type: "geometry",
    shape: "circle",
    label: {
        use: "property",
        value: "geo.name"
    },
    axis_y: {
        use: "indicator",
        value: "lex",
        scale: 'linear'
    },
    axis_x: {
        use: "indicator",
        value: "gdp_per_cap",
        scale: 'linear',
        unit: 100
    },
    size: {
        use: "indicator",
        value: "pop",
        scale: 'log'
    },
    color: {
        use: "indicator",
        value: "lex",
        domain: ['#F77481', '#E1CE00', '#B4DE79']
    }
}   
```

In this case, we are using hooks for different purposes such as ```label```, ```axis``` and ```size``` and ```color``` of the circles in bubble-chart. Let's take the size and follow it bottom-up.

Size hooks to population indicator in our data. To read it better, we can paraphrase it to our hook language. Size hooks to the indicator with value *pop*, *circles* of bubble chart will be *scaled* with *logarithmic* scale.

In order to get the related data from size hook, bubble-chart component has the following lines of code:
```js
var value = this.model.marker.size.getValue(dataObject);
```
###Types of hooks

There are 4 types of hooks:

*  **value**: hooks to a specific value
*  **property**: hooks to an entity property (e.g.: "geo.name", "geo.region"...)
*  **indicator**: hooks to an indicator (e.g.: "pop", "lex", "gdp_per_cap")
*  **time**: hooks to a property of time (e.g.: "start", "end") (WIP)

The type of hook is determined by the attribute `use`, and the specific hooked data is passed through `value`.

***

##### [< Previous](https://github.com/Gapminder/vizabi/wiki/Vizabi-Models) | [Next Page >](https://github.com/Gapminder/vizabi/wiki/Responsive-Design)
