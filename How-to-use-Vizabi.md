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
<script src="[path-to-vizabi]/lib/requirejs/vizabi.js"></script>
<script src="[path-to-vizabi]/dist/vizabi.js"></script>
```

####Initializing and rendering vizabi

Vizabi will render itself in a div of your choice. So, you may start a simple bar-chart with the following command:
```
<div id="my-cool-bar-chart"></div>
<script>
   myBarChart = new Vizabi("bar-chart", "#my-cool-bar-chart", options);
</script>
```

The initialization format is quite simple: Vizabi(<_name-of-tool_>, <_div-id_>, <_options_>)

####The options

####The state

####Basic template

##### [< Previous](https://github.com/Gapminder/vizabi/wiki/Quickstart) | [Next Page >](https://github.com/Gapminder/vizabi/wiki/API-Overview)