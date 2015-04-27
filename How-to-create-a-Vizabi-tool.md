### Create a Vizabi Tool

**IMPORTANT** The easiest way to create a new tool is to use our generator. Navigate to the root folder of vizabi using the terminal and run:

```sh
yo vizabi
```

Follow instructions as presented. If you're creating a component and a tool, it's always easier to start from the component.

---

Otherwise, do it manually.

In order to create a Vizabi tool, follow these steps:

* Create a folder called ```my-tool-name``` under ```tools/```.

   *NOTE*: In case you would like to add an example tool, you should add the tool under ```_examples``` and in case   you are developing a tool for Gapminder foundation and according to the style and requirements defined by Gapminder,     you should create it under ```_gapminder```. 
* Inside the folder create three files: ```my-tool-name.js```, ```my-tool-name.scss``` and ```my-tool-name.html```. The JavaScript file will contain the module code and Sass files will embed the styling and template of your tool will be in the HTML page.
* Code your tool's Javascript module. You need to implement an ```init``` method in which you can call the init function of the module you are extending, namely component. Also, you define a ```toolModelValidation``` (Follow the comment in the following code chunks) function that sets the rule for a valid model in your tool.

```js
var myTool = Tool.extend({
        init: function(parent, options) {
            // initial parameters
            this.name = 'my-tool-name';
            this.template = "tools/my-tool-name/my-tool-name";

            //add components here
            this.components = [{
                component: '_examples/bar-chart',
                placeholder: '.vzb-tool-viz',
                model: ["state.time", "state.entities", "state.marker", "language"] //pass models to component
            }, {
                component: '_gapminder/buttonlist',
                placeholder: '.vzb-tool-buttonlist',
                model: ['state', 'ui', 'language'],
                buttons: ['fullscreen']
            }, {
                component: '_gapminder/timeslider',
                placeholder: '.vzb-tool-timeslider',
                model: ["state.time"]
            }];

            //set default options
            this.default_options = {
                ...
            };

            ...

            // this calls init method of the component
            this._super(parent, options);
        },

        toolModelValidation: function(model) {
            // Define the validation model of your tool's model
        }
    });

    return myTool;
```
* Code your HTML template to contain different divs for each component. The following template has a title and a tool in which ```time-slider``` and ```buttonlist``` sub-components exist:
```html
<div class="vzb-tool vzb-tool-<%- (name || "") %>">
	<div class="vzb-my-tool-title"></div>
	<div class="vzb-my-tool-content">
		<div class="vzb-my-tool-stage">
			<div class="vzb-my-tool-buttonlist"></div>
			<div class="vzb-my-tool-time-slider"></div>
		</div>
	</div>
</div>
```
* Create your tool styles with SASS like the following code:
```css
.vzb-my-tool-title {

	/* import your specific subcomponent styles */
        @import '[path-to-subcomponent-style-file]';
	...
}
```

See the [BAR CHART EXAMPLE](https://github.com/Gapminder/vizabi/tree/develop/src/tools/_examples/bar-chart).

***

#####[< Previous](https://github.com/Gapminder/vizabi/wiki/Vizabi-Base-Modules) | [Next Page >](https://github.com/Gapminder/vizabi/wiki/How-to-create-a-Vizabi-component)