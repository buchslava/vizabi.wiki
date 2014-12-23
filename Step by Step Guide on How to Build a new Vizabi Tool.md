In this step-by-step guide, we show how to create a new Vizabi tool. Let's suppose the tool that we want to develop looks like the following image and let us call the tool  pop-slider or *Population Slider*. 

![](http://s7.postimg.org/vrowjw6wr/final_1.png)

If you see closely, in mobile version, the numbers are represented in millions. We included such features to show you how you can develop responsive Vizabi tools. 

As you can see, There are three different components in the image above. There is a label that represents the year, a label that represents a combination of countries and their corresponding population values.

![](http://s29.postimg.org/6vtt0yz1z/components.png) 


### Create Popslider Tool

* We create a folder named *popslider* under ```src/components/_examples```. After that, we add three files, namely ```pop-slider.js```, ```pop-slider.html``` and ```_pop-slider.scss```.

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

TO BE CONTINUED
 
