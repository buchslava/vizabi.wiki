####Adding necessary files
In order to use Vizabi, you need to add the javascript library (vizabi.js) and the stylesheets (vizabi.css) to your HTML page.

Add vizabi.css to the head of your page:
```
<link rel="stylesheet" href="[path-to-vizabi]/dist/vizabi.css">
```

Add vizabi.js to the head or body of your page:
```
<script src="[path-to-vizabi]/dist/vizabi.js"></script>
```

**If you are in development mode**, [requirejs](http://requirejs.org/) will also be required (to be changed upcoming version). The required files will be in the lib folder after you install vizabi. It is important that requirejs comes before vizabi.js.
```
<script src="[path-to-vizabi]/lib/requirejs/requirejs.js"></script>
<script src="[path-to-vizabi]/dist/vizabi.js"></script>
```


####Initializing and rendering vizabi

Vizabi will render itself in a div of your choice. So, you may start a simple bar-chart with the following command:
```
<div id="my-cool-bar-chart"></div>
<script>
   var myBarChart = new Vizabi("bar-chart", "#my-cool-bar-chart", options);
</script>
```

The initialization format is quite simple: Vizabi(<_name-of-tool_>, <_div-id_>, <_options_>)


####The options
Vizabi receives an object with the visualization **options**. The options may contain the state, language information, data source and event listeners.

Example:
```
var myBubbleChart = new Vizabi("bubble-chart", "#bubble-chart", {
   state: { ... },
   data: { ... },
   language: 'en',
   bind: { ... },
   ready: function() { ... }
});
```

The full list of options and further details is explained in the [API Overview](https://github.com/Gapminder/vizabi/wiki/API-Overview).


####The state

The **state** is one of the options object, as seen above. It defines what data is being fetched and displayed in vizabi. Each tool may have some specific characteristics for their states, but in general, they look like the following example:

```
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

The example above dictates that vizabi should show Sweden, Norway and Finland, between 2001 and 2009, with the initial displayed year being 2005, and fetch 3 indicators (lex, gdp and pop), all of which should be linearly rendered.


####Basic template

You can use the following basic example to get started. You may also want to check out the examples folder at `dist/examples/`. There you will find a number of HTML files for reference.

```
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