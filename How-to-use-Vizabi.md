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
Vizabi may receives an object with the visualization **options**. The options usually contains ```state```, ```language```, ```data```, ```ui``` and ```bind```.

Example:
```js
var myBubbleChart = new Vizabi("bubble-chart", "#bubble-chart", {
   state: { ... },
   data: { ... },
   ui: { ... },
   language: { ... },
   bind: { ... }
});
```

Further details are explained in the [Vizabi Options] page (https://github.com/Gapminder/vizabi/wiki/Vizabi-Options).

####Basic template

You can use the following basic example to get started. You may also want to check out the examples folder at `dist/examples/`. There you will find a number of HTML files for reference.

```html
<html>
<head>
    <title>Basic Template</title>

    <!-- Add vizabi stylesheet -->
    <link rel="stylesheet" href="[path-to-vizabi]/dist/vizabi.css">
</head>

<body>
	<!-- Placeholder div -->
	<div id="my-example"></div>
 
        <!-- Add vizabi javascript -->
        <script src="[path-to-vizabi]/dist/vizabi.js"></script>
	<script>
		// starting vizabi
		var myBarChart = new Vizabi("bar-chart", "#my-example");
	</script>

</body>
</html>
```

***

##### [< Previous](https://github.com/Gapminder/vizabi/wiki/Quickstart) | [Next Page >](https://github.com/Gapminder/vizabi/wiki/Vizabi-Options)