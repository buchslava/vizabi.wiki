### Create a Vizabi Tool

In order to create a Vizabi tool, follow these steps:

1. Create a folder called ```my-tool-name``` under ```tools/```.
2. Inside the folder create three files: ```my-tool-name.js```, ```my-tool-name.scss``` and ```my-tool-name.html```. The JavaScript file will contain the module code and Sass files will embed the styling and template of your tool will be in the HTML page.
3. Code your tool's Javascript module. You need to impelement an ```init``` method in which you can call the init function of the module you are extending, namely component. In Vizabi queries are implemented at tool level, therefore you need to initialize the query in your tool module

```js
var myTool = Tool.extend({
        init: function(parent, options) {
            // initial parameters
            this.name = 'bar-chart';
            this.template = "tools/my-tool-name/my-tool-name";
            this.placeholder = options.placeholder;
            this.state = options.state;

            //add components here
            this.addComponent('[component-name]', {
                placeholder: '[component-place-holder-selector]'
            });
            ...

            // this calls init method of the component
            this._super(parent, options);
        },

        getQuery: function() {
           // create query for fetching data here
        }
    });

    return myTool;
```
4. Code your HTML template to contain different divs for each component. The following template has a title and a tool in which ```time-slider``` and ```buttonlist``` sub-components exist:
```html
<div class="<%- (name || "") %> vizabi-tool">
	<div class="my-tool-title"></div>
	<div class="my-tool-content">
		<div class="my-tool-stage">
			<div class="my-tool-viz"></div>
			<div class="my-tool-subcomponent1"></div>
		</div>
		<div class="my-tool-subcomponent2"></div>
	</div>
</div>
```
5. Create your tool styles with SASS like the following code:
```css
@import '../_tool.scss';

.bar-chart {
	@extend .vizabi-tool;

	/* import subcomponent styles */
        @import '[path-to-subcomponent-style-file]';
	...
}
```

#####[< Previous](https://github.com/Gapminder/vizabi/wiki/Base,-Tools-and-Components) | [Next Page >](https://github.com/Gapminder/vizabi/wiki/How-to-create-a-new-component)