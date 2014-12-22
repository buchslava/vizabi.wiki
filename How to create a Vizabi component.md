### Create a Vizabi Component

In order to create a Vizabi component, follow these steps:

* Create a folder called ```my-component-name``` under ```components/```.

   *NOTE*: In case you would like to add an example tool, you should add the tool under ```_examples``` and in case   you are developing a tool for Gapminder foundation and according to the style and requirements defined by Gapminder,     you should create it under ```_gapminder```. 
* Inside the folder create three files: ```my-component-name.js```, ```my-component-name.scss``` and ```my-component-name.html```. The JavaScript file will contain the module code and SASS files will embed the styling and template of your tool will be in the HTML page.
* Code your component's Javascript module. You need to implement an ```init``` method in which you can call the init function of the module you are extending, namely components. Other methods that are to be used are ```domReady```, ```resize``` and ```modelReady```:

```js
var myComponent = Component.extend({
        init: function(parent, options) {
            // initial parameters
            this.name = 'my-component-name';
            this.template = "components/my-component-name/my-component-name";

            // this calls init method of the component
            this._super(parent, options);
        },

        domReady: function() {
           // initialize elements here, for example SVG elements. domReady will be called only once
        },
        modelReady: function() {
          // the main drawing can happen here. Modelready is called each time after a change in any bind model is set
        },
        resize: function() {
          // how component will react in change of size of its placeholder
        }
    });

    return myComponent;
```
* Code your HTML template to contain different divs for each component. The following template has an SVG which contains a ```graph-container```, and elements for ```axis```, ```axis-title``` and ```labels```:
```html
<svg class="vzb-my-component-name">
	<g class="vzb-a-graph-component">
		<g class="vzb-graph-container"></g>
		<text class="vzb-y-axis-title vzb-title"></text>

		<g id="vzb-x-axis axis x"></g>
		<g id="vzb-y-axis axis y"></g>

		<g id="vzb-axis-labels">
		</g>
	</g>
</svg>
```
* Create your component styles with SASS like the following code:
```css
/* Styles which will be applied to component */
.vzb-my-component-name {


}

/* Handle different styles for each size */
&.medium {
    .vzb-component-name {
        @include font-size(15px);
    }
}

&.small {
    .vzb-component-name {
        @include font-size(12px);
    }
}
```

Note: It is possible to create a new Vizabi module only by adding the Javascript module. 

***

##### [< Previous](https://github.com/Gapminder/vizabi/wiki/How-to-create-a-Vizabi-tool) | [Next Page >](https://github.com/Gapminder/vizabi/wiki/Responsive-Design)