### Create a Vizabi Tool

In order to create a Vizabi tool, follow these steps:

1. Create a folder called ```my-tool-name``` under ```tools/```.
1. Inside the folder create three files: ```my-tool-name.js```, ```my-tool-name.scss``` and ```my-tool-name.html```. The JavaScript file will contain the module code and Sass files will embed the styling and template of your tool will be in the HTML page.
1. Code your tool's Javascript module. You need an init method in which you can call the init function of the module you are extending (here, component).
```js
var barChart = Tool.extend({
        init: function(parent, options) {
            this.name = 'bar-chart';
            this.template = "tools/bar-chart/bar-chart";
            this.placeholder = options.placeholder;

            this.state = options.state;
            // this is where hardcoded defaults can kick in (if( missing props in state {....}))

            //add components here
            this.addComponent('[component-name]', {
                placeholder: '[component-place-holder-selector]'
            });
            ...

            this._super(parent, options);
        },

        getQuery: function() {
           // create query for fetching data here
        }
    });

    return barChart;
```
1. Code
##### [< Previous](https://github.com/Gapminder/vizabi/wiki/Base,-Tools-and-Components) | [Next Page >](https://github.com/Gapminder/vizabi/wiki/How-to-create-a-new-component)