#Contents

1. [Let's hook things up](https://github.com/Gapminder/vizabi/wiki/Latest-changes-to-develop-explained:-Dec-2nd#1-lets-hook-things-up)
2. [Types of hooks](https://github.com/Gapminder/vizabi/wiki/Latest-changes-to-develop-explained:-Dec-2nd#2-types-of-hooks)
3. [Entities](https://github.com/Gapminder/vizabi/wiki/Latest-changes-to-develop-explained:-Dec-2nd#3-entities)
4. [Data queries got simpler and local](https://github.com/Gapminder/vizabi/wiki/Latest-changes-to-develop-explained:-Dec-2nd#4-data-queries-got-simpler-and-local)
5. [Expecting Models](https://github.com/Gapminder/vizabi/wiki/Latest-changes-to-develop-explained:-Dec-2nd#5-thats-not-all-expecting-models)
6. [Main methods renamed](https://github.com/Gapminder/vizabi/wiki/Latest-changes-to-develop-explained:-Dec-2nd#6-renaming-main-methods)
7. [Understanding the available events](https://github.com/Gapminder/vizabi/wiki/Latest-changes-to-develop-explained:-Dec-2nd#7-understanding-the-available-events)
8. [Quick summary](https://github.com/Gapminder/vizabi/wiki/Latest-changes-to-develop-explained:-Dec-2nd#8-quick-summary)
9. [Call for action](https://github.com/Gapminder/vizabi/wiki/Latest-changes-to-develop-explained:-Dec-2nd#9-call-for-action)

**A few changes to Vizabi develop branch today are important to note. Here are a few things that you should know before merging!**

##1. Let's hook things up

Connecting a piece of information to a model may be extremely powerful and lead us to flexibility in building tools and visualizations that can show A LOT of different things using the same tools and components. Vizabi is a framework that often needs to seek those solutions that embrace multiple use cases. This is one of them. Say hi to our **hooks**.

**Before explaining them further, let me show you something cool using an example:**

[Click to see the bubble chart with hooks](http://static.gapminder.org/vizabi/data-hooks/preview_pages/_examples/bubble-chart.html)

[![Bubble Hooks](http://oi59.tinypic.com/w0qgqe.jpg)](http://static.gapminder.org/vizabi/data-hooks/preview_pages/_examples/bubble-chart.html)

In this example, you can **change which piece of information will be used** for the `axis_x`, `axis_y`, `color`, `size` and `label`. If you missed that, go back and check it out again :) That makes this bubble chart extremely reusable and powerful because if we have a database with many indicators and properties, we can have an enoumous number of possible visualizations and we can dissect the dataset in many different ways.

*For that to happen, we had to dig into some core concepts and change a few things. It's what we'll call _data hooks_. Let's look at them.*

[Check out another example](http://static.gapminder.org/vizabi/data-hooks/preview_pages/_examples/pop-slider.html)
### The state shows the hooks

The state object in vizabi `options` may look like this now:

```javascript
var options = {
    state: {
        //time properties
        time: {
            start: "1800",
            end: "2014",
            speed: 300,
            value: "1995",
        },
        //entities we want to show
        entities: {
            show: [{
                dim: "geo",
                filter: {
                    "geo": ['swe', 'nor', 'usa'],
                    "geo.category": ["country"]
                }
            }]
        },
        //my personalized model called "row"
        row: {
            //hooks
            label: {
                use: "property",
                value: "geo.name"
            },
            number: {
                use: "indicator",
                value: "pop"
            }
        }
    },
    ...
}
```

See that little comment that reads "hooks" up there? I'll talk about those!

###This state can be interpreted as:
Using the model `row.label`, I want to have the names of the geographies (property `geo.name`). Under `row.number`, I'd like to have the value of the population (indicator `pop`).

###What are hooks?
Hooks are these *models* that have the special ability to connect to a piece of data and are able to provide them in various scenarios (for more details, see *"What are hooks hooked to?"*  under the next section). They have these special attributes `use` and `value`, which *vizabi* uses to understand what is being linked to what.  **They are configurable**, so the state may change at any time and hooks must rewire to the correct information during execution. It sounds complicated but it's not complicated to use.

###So my components can use those hooks!

Using the example state above, if I want to get the name of a country to display in my label, I will do something like this:

```javascript
var label = this.model.row.label.getValue({ geo: "swe", time: "2012" });
```

`label` will be `Sweden` because it is hooked to the property `geo.name`.

The cool thing about it is that if I now "hook" this `label` to another piece of information by simply changing the `state`, it will show something else other than the `geo.name`. **Most importantly, nothing in the code will change.**

```javascript
var options = {
    state: {
    	...
        row: {
            label: {
                use: "indicator",
                value: "lex"
            },
            ...
        }
    },
    ...
}
```
Now the label would show the indicator `lex` instead of the name of the country.
The following line does not change at all in my component:

```javascript
var label = this.model.row.label.getValue({ geo: "swe", time: "2012" });
```

And now `label` is `79`, the life expectancy of Sweden in 2012.


###Here's ~~a better~~ another example:

Let's say I want to color a **bubble by region** in a bubble chart. I could have a state like this:

```javascript
var options = {
    state: {
    	...
        bubble: {
            color: {
                use: "property",
                value: "geo.region",
                domain: ["#FFCC00", "#CC0000"]
            }
        }
    },
    ...
}
```
When I use it in my component, it would return a color (either `#FFCC00` or `#CC0000`), according to the region:

```javascript
var color = this.model.bubble.color.getValue({geo:"swe",time:"2012"});
```

Now, let's say the user wants to change all bubbles to grey - forget the regions! This can be accomplished by simply changing the state:

```javascript
var options = {
    state: {
    	...
        bubble: {
            color: {
                use: "value",
                value: "#666666"
            }
        }
    },
    ...
}
```

In fact, [the component would be agnostic on the reason](https://github.com/Gapminder/vizabi/blob/develop/src/components/_examples/indicator-display/indicator-display.js#L99) about *why* a new color is being returned. It's all hooked to either a property, or an indicator, or a value... Which leads me to the different types of hooks.

##2. Types of hooks

There are 4 types of hooks:

*  **value**: hooks to a specific value
*  **property**: hooks to an entity property (e.g.: "geo.name", "geo.region"...)
*  **indicator**: hooks to an indicator (e.g.: "pop", "lex", "gdp_per_cap")
*  **time**: hooks to a property of time (e.g.: "start", "end") (WIP)

The type of hook is determined by the attribute `use`, and the specific hooked data is passed through `value`. Example (in the state):

```javascript
color: {
    use: "indicator",
    value: "geo.name"
    ...
}
```
### Hooks are also Models
 
Let's not forget, however, that these hooks are `models`. That means they also share all the set/get properties models do, they also trigger events and so on. And if they are not generic `hooks`, they might have extra functionality and attributes. For example, the color hook also supports the attribute *domain*, which is an array with colors.

See `models/color.js`.

Like models, you can give them the name you want. But if you want to use certain predefined hooks, like `color`, `size` and `axis`, you must use that prefix to your name. See [link to previous changes].


### What are these hooks hooked to?
Hooks generally hook to the "closest" `data`, `entities`, `time` and `language` models. It's not general use to hook it to something else, *but it can be done and it is supported*. Talk to me if you need that feature and I can explain it and we can document it better somewhere.

* *example use case: if you need one hook to be hooked to one data source, and another hook to be hooked to a different data source, and both need to be at the same scope. Example here: [LINK]*


##3. Entities

As you probably noticed, hooks were not the only thing that changed in the state. There is an `entities` object that wasn't there before.

`entities` holds what we want to show in our tool. The `entities` model is a bit more complex, but also more powerful. Previously, we only used `show`. **This is how it looks**:

```javascript
var options = {
    state: {
        ...
        entities: {
            show: [{
                dim: "geo",
                filter: {
                    "geo": ['swe', 'nor', 'usa'],
                    "geo.category": ["country"]
                }
            }],
            selected: [], //selected entities
            brushed: [] //brushed entities
        },
        ...
    },
    ...
}
```

The most important feature we should notice is that the dimension `geo` is not hardcoded as a key, like it used to be. So it is flexible enough to show something else other than geographic locations. It could show, for instance, "companies" if we wanted to show data for companies. In fact, [there is a very fictional example here](http://static.gapminder.org/vizabi/data-hooks/preview_pages/_examples/company-bubbles.html).

##4. Data queries got simpler and local

This is a central topic to the issues we've been having recently with data loading and data sources. Many of the problems come from the concept that there's one master set of queries per `tool`. Then, the developer of the tool would've had to take into account all the different information needed by that tool and share that resource with all its components.

So, as a follow-up to that issue, now **there is no central getQuery that combines all things** ([before](https://github.com/Gapminder/vizabi/blob/059b855a063dcab7635a4f5aecdef1c8ccbf2251/src/tools/_examples/pop-slider/pop-slider.js#L66) and [after](https://github.com/Gapminder/vizabi/blob/develop/src/tools/_examples/pop-slider/pop-slider.js#L62)). Queries became scattered and each `hook` queries for its own data. If a hook wants `geo.name`, it will only query for that, alongside with the other necessary identification fields (*dimension and time*).

The data manager [was improved a bit](https://github.com/Gapminder/vizabi/blob/develop/src/base/data.js#L103) to cache for repeated queries (for same information) and later we can improve it to have a buffer and send a bunch of queries at once to the server - that can be an optimization.

### Retrieving data

You can still use `getItems()`, but now you use it from a hook.

Example:

```javascript
this.model.bubble.color.getItems();
```
could output the following array of results:

```
[{ geo: "swe", time: "1990", value: "#cc00cc"},
 { geo: "swe", time: "1991", value: "#660066"},
 { geo: "swe", time: "1992", value: "#990099"},
... ]
```

You can also get part of the items passing a filter argument: `getItems(object)`. E.g.: `getItems({ time: '2012'})`:

```javascript
this.model.bubble.color.getItems({ time: '2012'});
```
could output the following array of results:

```javascript
[{ geo: "swe", time: "2012", value: "#cccccc"},
 { geo: "nor", time: "2012", value: "#666666"},
 { geo: "usa", time: "2012", value: "#333333"}, ... ]
```

Or you can filter out fields you need: `getItems(array)`. E.g.: `getItems(["geo", "value"])`:

```javascript
this.model.bubble.color.getItems(["geo", "value"]);
```

could output something like this:

```javascript
[{ geo: "swe", value: "#cccccc"},
 { geo: "swe", value: "#666666"},
 { geo: "usa", value: "#333333"}, ... ]
```

#### Example at component level:

If you want to loop through items to create bubbles for the year "2012", you could do something like this:

```javascript
var _this = this,
	data = this.model.bubble.color.getItems({ time: '2012' });
	
	this.bubbles.selectAll('.bubble')
				.data(data)
				.append('circle')
				.style('fill', function(d) {
					return d.value;
				})
				.attr('r', function(d) {
					//use the same id to get a value from another hook
					return _this.model.bubble.size.getValue(d);
				})
```

##5. That's not all. *Expecting* models...
Previously, when starting components, you would pass any models you wanted, like this:

```javascript
this.components = [{
	component: "_gapminder/line-chart",
	placeholder: ".vzb-my-div"
	model: ["time", "data", "show"]
}]
```

This was OK, **but there were a few problems**:

1. We could never change the names
2. We could not have two models of the same type being passed to a component ([issue #40](https://github.com/Gapminder/vizabi/issues/40))

**So, instead**, each component now **expects** certain models in order, and gives them the name it wants. Look at how a component could be expecting its model to look like:

```javascript
init: function() {
   ...
   this.model_expects = ["myData", "time", "time2", "lines"] 
   ...
}
```

See example [here](https://github.com/Gapminder/vizabi/blob/develop/src/components/_examples/indicator-display/indicator-display.js#L20)

And when we instantiate the component, we do it like this:

```javascript
this.components = [{
	component: "_gapminder/line-chart",
	placeholder: ".vzb-my-div"
	model: ["data", "state.time", "state.time_overlay", "state.lines"] //names from options
}]
```

The component would receive `data`, `state.time`, `state.time_overlay` and `state.lines`, but inside the component, they would have the names `myData`, `time`, `time2` and `lines` and can be accessed normally using `this.model.myData`, `this.model.time`, `this.model.time2` and `this.model.lines`. **This prevents us from having to change component code if we change names**. And it also allows us to receive the same type of model or hook multiple times.

##6. Renaming main methods

The main methods we work with when developing tools and components are `postRender`, `update` and `resize`. `postRender` was originally called that because it came after rendering the template (in `component.js`), but that became confusing. So now these are the new proposed names for these methods:

* `domReady`: called only once, when the template is ready - *primarily used for selection of elements in the template and basic initializations that need to wait for the template to be executed*
* `modelReady`: called everytime the model changes - *primarily used for data-related operations*
* `resize`: called everytime the size changes - *primarily used for size-related operations*

See example [here](https://github.com/Gapminder/vizabi/blob/develop/src/components/_examples/indicator-display/indicator-display.js#L30)

###An alternative way of developing:

As pointed out by [this issue #32](https://github.com/Gapminder/vizabi/issues/32), you can also listen directly to events. You could use something like this:

```javascript
//model event
this.model.on("change", function() {
	...
});

//component event resize
this.on("resize", function() {
	...
});
```

[Check example here](https://github.com/Gapminder/vizabi/blob/feature/data-hooks/src/components/_examples/bubble-chart/bubble-chart.js#L55)

You can also get the event that triggered the change by using an argument:

```javascript
//model event
this.model.time.on("change", function(evt) {
	console.log("This is what triggered this event", evt);
});
```

###Be as specific as you need:

With that approach, you can be as specific as you want, listening to specific events:

```javascript
this.model.time.on("change:speed", function() {
    //this will only be called when the speed of time changes
});
```

If you want to listen to multiple things you can also try this:

```javascript
this.model.time.on({
	"change": function(evt) {
    	//this will be called whenever anything in model.time changes
    	//you can even check the specific event in evt
	},
	"change:speed": function() {
    	//this will only be called when the speed of time changes
	},
	"change:start": function() {
    	//this will only be called when the start of time changes
	},
	"change:value": function() {
    	//this will only be called when the value of time changes
	}
});
```

##7. Understanding the available _events_ 

The available events for models are:

* `init`: called when the model starts to be initialized
* `set`: called when the model is set, all values are in place, but not necessarily data yet.
* `change`: called when a value in the model changes
* `load_start`: called whenever we start loading data 
* `load_end`: called whenever we finish loading data
* `load_error`: called whenever there's an error in loading data
* `ready`: called whenever the model is totally ready (all data in place and validated)

This means that you can use any of those in a component like this:

```javascript
this.model.on(<event>, <function>);
```

Most times, we'll use `ready`, `change` and `set`, I believe. And there are also events for specific submodels and value changes. For example: Listening to `change:time:start` will only be called when the start of time changes.


The available events for components are:

* `dom_ready`
* `resize`

This means that you can use any of those in a component like this:

```javascript
this.on(<event>, <function>);
```

You can also pass many events as an object. Example:

```javascript
this.model.time.on({
	'change.value': function() {
		//do something
	},
	'change.speed': function() {
		//do something else
	},
});
```


### Debugging events
If you want, you can debug which events are being triggered or bound by turning `_debugEvents` on a model or component: 

```javascript
init: function(...) {
	this._debugEvents = true; //possible values: true, false, "bind", "trigger"
}
```

This will print them in the console. `"bind"` will only print when binding and `"trigger"` only the ones being triggered. `true` will print both.

##8. Quick Summary

* Hooks (special type of model "hooked" to data) are in place
* There are different types of hooks: `value`, `property`, `indicator` & `time`
* The state format changed a little, with `entities`
* Data queries are specific to each hook.
* There were a few changes in events and it became a bit more clear how we can benefit from them
* Components expect certain models, and they can have local names, increasing decoupling of components from tools (which is good)
* The main methods in components have been renamed
* There's a lot to be done :)

##9. Call for action

Please, try out those changes, adapt your tools, and let's move from this. I guess this is a must with the recent changes. Also, feel free to comment the code, etc.

Also, there are other important things we need to do in general:

* Update official documentation (this doesn't page count!)
* Bubble chart (example) is quite hacked because we kept changing it quickly to showcase things, and it's an important one, we need to clean it up and start with features
* Improve preview page, including "SET STATE" and the ability to share links: [[issue #24](https://github.com/Gapminder/vizabi/issues/24)]
* Bring any broken examples back (Angie: [mountain chart done](http://static.gapminder.org/vizabi/feature/mountain-chart/preview_pages/_examples/mountain-chart.html))
* ~~Update generator~~ *Update: [done!](https://github.com/Gapminder/generator-vizabi/commit/b8f6323831a4875da518eba88fc32c8e835e66bb)*
* Basic Testing (UI [[issue #25](https://github.com/Gapminder/vizabi/issues/25)] and unit as well)

~~Raise your hand~~ Comment if you can contribute to them (I'll post/link issues soon). Thanks for reading and sorry for the enormous text. I hope I'm helping and reach me or post issues if something is confusing or not working.