In this step-by-step guide, we show how to create a new Vizabi tool. Let's suppose the tool that we want to develop looks like the following image and let us call the tool  pop-slider or *Population Slider*. 

![](http://s7.postimg.org/vrowjw6wr/final_1.png)

If you see closely, in mobile version, the numbers are represented in millions. We included such features to show you how you can develop responsive Vizabi tools. 

As you can see, There are three different components in the image above. There is a label that represents the year, a label that represents a combination of countries and their corresponding population values.

![](http://s29.postimg.org/6vtt0yz1z/components.png) 


### Create Popslider Tool

#### Add the Tool JS and HTML Template
We create a folder named *popslider* under ```src/components/_examples```. After that, we add three files, namely ```pop-slider.js```, ```pop-slider.html``` and ```_pop-slider.scss```.

We first start by creating an HTML page that will embed our tool. In this page, we need a ```placeholder``` div. After that we create an option object and then we pass it to the instance of our tool that we will develop in future:

```js
var options = {
//state (how vizabi should work)
state: {
    //time properties
    time: {
        unit: "year",
        start: "1800",
        end: "2014",
        step: 1,
        speed: 300,
        value: "1995"
    },
    //entities we want to show
    entities: {
        show: {
            dim: "geo",
            filter: {
                "geo": ['swe', 'nor', 'usa', 'aus'],
                "geo.category": ["country"]
            }
        }
    },

    row: {
        label: {
            use: "property",
            value: "geo.name"
        },
        number: {
            use: "indicator",
            value: "pop"
        },
        color: {
            use: "property",
            value: "geo.region",
            //red, yellow, green, blue
            domain: ["#F77481", "#E1CE00", "#B4DE79", "#62CCE3"]
        }
    }
},

//data properties
data: {
    reader: "local-json",
    path: "../../data-waffles/examples/{{LANGUAGE}}/basic-indicators.json"
},

//language properties
language: {
    id: "en",
    strings: {
        "en": {
            "intro_text": "This example shows the tool Pop Slider with model adaptations and data support"
        },
        "pt": {
            "intro_text": "Esse exemplo mostra a Pop Slider com adaptações em model and suporte a dados"
        }
    }
},

//ui (how should vizabi look)
ui: {}
};

showState(options.state);
myVizabi = new Vizabi("_examples/pop-slider", "#placeholder", options);
```

We create three files: ```pop-slider.js```, ```pop-slider.html``` and ```_pop-slider.scss``` under ```src/components/_examples```. We start off with our template file. We structure the template to look like following. As you can see there is a placeholder div for each component in the tool-content placeholder. 

```html
<div class="vzb-tool-pop-slider">
	<div class="vzb-tool-content">
		<p class="vzb-tool-intro"><%= t("intro_text") %></p>
		<div class="vzb-tool-year"></div>
		<div class="vzb-tool-display"></div>
		<div class="vzb-tool-timeslider"></div>
	</div>
</div>
```

After that, we follow with pop-slider.js. We need to extend the Tool's base class. Tools usually will embed two very important functions: ```init``` and ```toolModelValidation```:

In the init function, we need set name of the tool, plus the path to the tool's template. We then add a mapping between the components that we will use or create to their corresponding placeholder:

```js
init: function(config, options) {

    this.name = 'pop-slider';
    this.template = "tools/_examples/pop-slider/pop-slider";

    //instantiating components
    this.components = [{
        component: '_examples/year-display',
        placeholder: '.vzb-tool-year', //div to render
        model: ["state.time"]
    }, {
        component: '_examples/indicator-display',
        placeholder: '.vzb-tool-display', //div to render
        model: ["state.row", "state.time"]
    }, {
        component: '_gapminder/timeslider',
        placeholder: '.vzb-tool-timeslider', //div to render
        model: ["state.time"]
    }];

    this._super(config, options);
}
```

After that, we need to set validation rules for our model. We just run a basic check on the consistency of time in the model and the fact that we have a ```row``` hook model to bind to:

```js
toolModelValidation: function(model) {
    var time = model.state.time,
        rows = model.state.row.label;


    //don't validate anything if data hasn't been loaded
    if (!rows.getItems() || rows.getItems().length < 1) {
        return;
    }

    var dateMin = rows.getLimits('time').min,
        dateMax = rows.getLimits('time').max;

    if (time.start < dateMin) {
        time.start = dateMin;
    }
    if (time.end > dateMax) {
        time.end = dateMax;
    }
}
```

####Add IndicatorDisplay component's JS and HTML Template
We need a component that will show values of indicators for each entity (here, countries) that are selected. For this, just like the tool, we add ```indicator-display```under ```src/components/_examples``` and we add ```indicator-display.js```, ```indicator-display.html``` and ```_indicator-display.scss```.

The HTML template in this case is really simple and just holds a single placeholder. It looks like the following:
```html
<div class="vzb-indicator-display">
</div>
```

Now we will create the ```indicator-display.js``` file which handles most of the logic in our popslider tool. In the ```init``` function, we set the name and path of template in the component like before. Also, we internally name the two models that were passed to indicator-display component from the tool before to 'row' and 'time:

```js
//Indicator Display
define([
    'd3',
    'lodash',
    'base/utils',
    'base/component'
], function(d3, _, utils, Component) {

    var IndicatorDisplay = Component.extend({


        init: function(options, context) {
            this.name = "indicator-display";
            this.template = "components/_examples/indicator-display/indicator-display";

            //define expected models for this component
            this.model_expects = ["rows", "time"];

            this._super(options, context);
        },


        domReady: function() {

        },

        modelReady: function() {

            var time = parseInt(d3.time.format("%Y")(this.model.time.value), 10),
                rows = this.model.rows.label.getItems(),
                countriesCurr = [];

            countriesCurr = _.filter(rows, function(d) {
                return (d.time == time);
            });


            this.element.selectAll("p").remove();

            this.element.selectAll("p")
                .data(countriesCurr)
                .enter()
                .append("p");

            this.resize();

        },

        resize: function() {
            var indicator = this.model.rows.number.value,
                _this = this;

            this.element.selectAll("p")
                .text(function(d) {
                    var id = _.pick(d, ["geo", "time"]),
                        label = _this.model.rows.label.getValue(id),
                        number = _this.model.rows.number.getValue(id),
                        string = label + ": ";
                    // Responsiveness Will be handled later
                    return number;
                })
                // Will set the color via row's color hook
                .style("color", function(d) {
                    return _this.model.rows.color.getValue(d);
                });
        },


    });

    return IndicatorDisplay;

});
```

As you can see, the ```modelReady``` handles model-related logic becasue that is the function that is called every time a model changes. As the model changes, just the text will be re-drawn. The resize function however is called when there is a change in the size of the placeholder. An important part of ```resize``` function is to handle responsive visual changes. We get back to this function later in *responsiveness and styles* section.

#### Add Year Display Component
As you could see in the mock, we need a component that basically shows the current year we are in. This component's template is also simple:
```html
<div class="vzb-year-display">
</div>
```
The main logic of Yeardisplay indicator lies in its ```year-display.js```:

```js
//Year Display
define([
    'd3',
    'lodash',
    'base/component',
    'base/utils'
], function(d3, _, Component, utils) {


    var YearDisplay = Component.extend({

        init: function(options, context) {
            this.name = "year-display";
            this.template = "components/_examples/year-display/year-display";

            //define expected models for this component
            this.model_expects = ["time"];

            this._super(options, context);
        },

        modelReady: function() {
            var time = this.model.time.getFormatted(); //gets formatted year
            this.element.html(time);
        }

    });

    return YearDisplay;

});

```

As you can see, in the ```init``` function only set one internal model: ```time```. When the time value in the time model changes, new year will be set in the placeholder of the component and that is all.

#### Add Vizabi Time Slider component

Vizabi comes up with a time slider component that you can find under ```src/components/_gapminder/timeslider```. We will use this timeslider component and we do not really need to worry about this component as it is the same across all Vizabi tool. 


Okay so far, you have done 80% of the job. So far, your tool should look something like the following:

<img src="http://i.imgur.com/Gahhuft.png" width=600 height=400>


You do not need to worry about this as we have not done something about adding styles and responsiveness.

#### Styles & Responsiveness

##### Make Year Display Responsive
###### Styles
We go inside the ```_year-display.scss``` and add the following styles:

```scss
//general styles
.vzb-year-display {
    color: $vzb-color-green;
    font-family: $vzb-font-family;
    font-weight: 700;
    font-size: 4em;
    padding: 20px;
}

//large specific styles
&.vzb-large, &.vzb-medium {
    .vzb-year-display {
        font-size: 7em;
    }
}

//medium specific styles
&.vzb-large {
    .vzb-year-display {
        font-size: 9em;
    }
}

```

You can see that the ```.vzb-year-display``` class keeps the general styles of the component that does not change in different sizes. However, we also set the responsive styles with ```&.vzb-large```, ```&.vzb-medium```.

###### JS
Yeardisplay component does not need any javascript code to perform the needed responsiveness. 

##### Make Indicator Display Responsive
###### Styles

We add the following styles to ```_indicator-display.scss```:

```scss
//general styles
.vzb-indicator-display {
    $indicatorColor: $vzb-color-grey;
    color: $indicatorColor;
    padding: 10px 30px;
    font-family: $vzb-font-family;
    overflow: hidden;
    overflow-y: scroll;
}

```
The style uses predefined reusable varibles such as $indicatorColor and $vzb-color-grey that are set under ```src/style/``` and we encourage you to use them as they are used across many tools and components in Vizabi. 

######JS
As we promised, we are going to re-visit the ```resize```function of Indicator display. Here, we use ```_this.getLayoutProfile()``` to get the size of the screen and we change how the numbers are being presented:

```js
resize: function() {
    var indicator = this.model.rows.number.value,
        _this = this;

    //todo: hooks can't be hacked like this
    this.element.selectAll("p")
        .text(function(d) {

            var id = _.pick(d, ["geo", "time"]),
                label = _this.model.rows.label.getValue(id),
                number = _this.model.rows.number.getValue(id),
                string = label + ": ";

            // Change the number format according to the size
            if (_this.getLayoutProfile() === 'small' && indicator === 'pop') {
                string += Math.round(number / 100000) / 10 + " M";
            } else if (indicator === 'pop') {
                string += Math.round(number).toLocaleString();
            } else {
                string += number.toLocaleString();
            }

            return string;
        })
        .style("color", function(d) {
            return _this.model.rows.color.getValue(d);
        });
}
```

##### Mashup: Add all styles to the tool
```scss
.vzb-tool-pop-slider {
    
    @extend .vzb-tool;
    @import'../../../components/_examples/year-display/year-display';
    @import'../../../components/_examples/indicator-display/indicator-display';
    @import'../../../components/_gapminder/timeslider/timeslider';
    
    //overwrite content style
    .vzb-tool-content {
        top: 0px !important;
    }
    .vzb-tool-intro {
        text-align: center;
        font-size: 14px;
        margin: 0px;
        padding: 20px 20px 0px 20px;
        line-height: 1.5;
        color: $vzb-color-grey;
    }
    .vzb-tool-year {
        text-align: center;
    }
    .vzb-tool-display {
        text-align: center;
    }
    .vzb-tool-timeslider {
        @include absolute(auto, 20px, 20px, 20px);
        display: block;
        height: 50px;
    }

    &.vzb-large, &.vzb-medium {
        .vzb-tool-year {
            @include absolute(40px, 50%, auto, 0px);
        }
        .vzb-tool-display {
        	@include absolute(40px, 0px, 10px, 50%);
        	text-align: left;
        }
    }
}
```
As you can see, the style section we need to extend the .vzb-tool class in the first step. Then we import the styles for each used component. After that, we set the styles for each placeholder and finally we add the devide dependent styles.

#### Congrats!

Congratulations, you made it! You made your first Vizabi tool called Popslider. If you hit some problems, you do not need to worry. We already have created the popslider according to this tutorial to ease your learning process. Check out the code here: [Vizabi Popslider Tool](https://github.com/Gapminder/vizabi/tree/develop/src/tools/_examples/pop-slider)
If you still could not get around your issue, post an issue in our Github page and we will definitely help!

Happy coding!

***

##### [< Previous](https://github.com/Gapminder/vizabi/wiki/Data:-Option,-Source,-Readers-and-Data-Object) | [Next Page >](https://github.com/Gapminder/vizabi/wiki/Vizabi-Components)