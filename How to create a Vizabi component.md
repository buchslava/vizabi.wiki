### Create a Vizabi Component

In order to create a Vizabi component, follow these steps:

* Create a folder called ```my-component-name``` under ```components/```.
* Inside the folder create three files: ```my-component-name.js```, ```my-component-name.scss``` and ```my-component-name.html```. The JavaScript file will contain the module code and SASS files will embed the styling and template of your tool will be in the HTML page.
* Code your component's Javascript module. You need to implement an ```init``` method in which you can call the init function of the module you are extending, namely components. Other methods that are to be used are ```postRender```, ```resize``` and ```update```:

```js
var myComponent = Component.extend({
        init: function(parent, options) {
            // initial parameters
            this.name = 'my-component-name';
            this.template = "components/my-component-name/my-component-name";
            this.placeholder = options.placeholder;
            this.state = options.state;

            // this calls init method of the component
            this._super(parent, options);
        },

        postRender: function() {
           // initialize elements here, for example SVG elements
        },
        update: function() {
          // the main drawing can happen here
        },
        resize: function() {
          // how component will react in change of size of its placeholder
        }
    });

    return myComponent;
```
* Code your HTML template to contain different divs for each component. The following template has an svg which contains a ```graph-container```, and elements for ```axis```, ```axis-title``` and ```labels```:
```html
<svg id="my-component-name">
	<g id="a-graph-component">
		<g id="graph-container"></g>
		<text id="y_axis_title" class="title"></text>

		<g id="x_axis" class="axis x"></g>
		<g id="y_axis" class="axis y"></g>

		<g id="axis_labels">
		</g>
	</g>
</svg>
```
* Create your component styles with SASS like the following code:
```css
/* Styles which will be applied to component */
#my-component-name {


}

/* Handle different styles for each size */
&.medium {
    #my-component-name {
        @include font-size(15px);
    }
}

&.small {
    #bar-chart {
        @include font-size(12px);
    }
}
```

Note: It is possible to create a new Vizabi module only by adding the Javascript module. See Vizabi's ```geo-picker``` component for more details.

***

##### [< Previous](https://github.com/Gapminder/vizabi/wiki/How-to-create-a-Vizabi-tool) | [Next Page >](https://github.com/Gapminder/vizabi/wiki/Responsive-Design)