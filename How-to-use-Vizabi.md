####Adding necessary files
In order to use Vizabi, you need to do the followings:

Add ```vizabi.css``` to the head of your page:
```html
<link rel="stylesheet" href="[path-to-vizabi]/dist/vizabi.css">
```

Add ```vizabi.js``` to the head or body of your page:
```html
<script src="[path-to-vizabi]/dist/vizabi.js"></script>
```

**If you are in development mode**, [requirejs](http://requirejs.org/) will also be required (to be changed upcoming version). The required files will be in the ```lib``` folder after you install vizabi. Remember that ```requirejs.js``` should be added before ```vizabi.js```:
```html
<script src="[path-to-vizabi]/lib/requirejs/requirejs.js"></script>
<script src="[path-to-vizabi]/dist/vizabi.js"></script>
```

####Initializing and rendering vizabi

Vizabi will render itself in a ```<div>``` of your choice. The initialization format is simple:

     Vizabi(<_name-of-tool_>, <_div-id_>, <_options_>)


So you can create the ```bar-chart``` tool with the following code:
```html
<div id="my-bar-chart"></div>
<script>
   var myBarChart = new Vizabi("bar-chart", "#my-bar-chart", options);
</script>
```

####Options
Vizabi receives an object with the visualization **options**. The options may contain the ```state```, ```language```, ```data```, ```model```, ```hooks``` or ```bind``` events.

Example:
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

The full list of ```options``` and further details is explained in the [API Overview](https://github.com/Gapminder/vizabi/wiki/API-Overview).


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
              },
              select: ['swe', 'nor', 'fin'],
              hover: ['swe'],
              entity_picker: {
                 visible: true
             }
       },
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
   }
}
```

The example above dictates that Vizabi should show Sweden, Norway and Finland, while Sweden is being hovered (extra hover-UI effects might be applied to it) between 2001 and 2009, with the years 1990-2012, and labels of the tool will be name of entities with 'geo' as their dimension (We will discuss dimensions, hooks such as labels and etc later in more details).  


#####Language
Here you can set the language in which the labels will be shown in the tool: 

```js
language: "en"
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

#####Events
Event listeners such as ```bind``` or ```ready``` can be set in the options:

```js
bind: {
      'change:state': function(state) {
           whenStateChanged();
      },
      'change:query': function(query) {
          whenQueryChanged();
      }
},
ready: function() {
      parseURL();
}
```



####Basic template

You can use the following basic example to get started. You may also want to check out the examples folder at `dist/examples/`. There you will find a number of HTML files for reference.

```html
<html>
<head>
    <title>Basic Template</title>

    <!-- Add vizabi stylesheet -->
    <link rel="stylesheet" href="[path-to-vizabi]/dist/vizabi.css">

    <!-- Add require js in dev mode -->
    <script src="[path-to-vizabi]/lib/requirejs/requirejs.js"></script>
    <!-- Add vizabi library -->
    <script src="[path-to-vizabi]/dist/vizabi.js"></script>
</head>

<body>
	<!-- Placeholder div -->
	<div id="my-example"></div>

	<script>
		// starting vizabi
		var myBarChart = new Vizabi("bar-chart", "#my-example", {
			state: { ... },
			language: "en"
		});
	</script>

</body>
</html>
```

***

##### [< Previous](https://github.com/Gapminder/vizabi/wiki/Quickstart) | [Next Page >](https://github.com/Gapminder/vizabi/wiki/API-Overview)