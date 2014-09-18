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
<div id="my-cool-bar-chart"></div>
<script>
   var myBarChart = new Vizabi("bar-chart", "#my-cool-bar-chart", options);
</script>
```

####Options
Vizabi receives an object with the visualization **options**. The options may contain the state, language, data and events.

Example:
```js
var myBubbleChart = new Vizabi("bubble-chart", "#bubble-chart", {
   state: { ... },
   data: { ... },
   language: 'en',
   bind: { ... },
   ready: function() { ... }
});
```

The full list of options and further details is explained in the [API Overview](https://github.com/Gapminder/vizabi/wiki/API-Overview).


#####State

The **state** is one of the options object. It defines the data that will be fetched and displayed in the tool. Each tool may have some specific characteristics for their states, but in general, they look like the following example:

```js
state: {
    show: {
          'geo': ['swe', 'nor','world'],
          'geo.category': ['country', 'planet']
    },
    timeRange: ["2000-2009"],
    time: 2007,
    indicator: ['lex', 'gdp', 'pop'],
    scale: ['linear', 'linear', 'linear']
}
```

The example above dictates that Vizabi should show Sweden, Norway and Finland, between 2001 and 2009, with the initial displayed year being 2005, and fetch 3 indicators (lex, gdp and pop), all of which should be linearly scaled on the axis.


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