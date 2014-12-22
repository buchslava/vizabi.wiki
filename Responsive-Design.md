### Vizabi Profiles

Vizabi supports three different profiles: ```small```, ```medium``` and ```large```. The ```small``` profile suits mobile devices, medium supports tablets and large supports the desktop browsers. Vizabi adds one of those three classes to the ```container``` depending on the resolution (and upon resize, it updates the class). You can add size-specific behavior through **CSS** or **JavaScript**. 

*Note*: We highly recommend the usage of class selectors in CSS with ```vzb``` as its prefix when declaring CSS styles in your tool/component.  

#### Responsive Design with CSS
Changing styles via CSS is specifically useful when you want to change general CSS attributes such as ```font-size```, ```color```, ```width``` and ```height``` and etc depending on the size of the container. Here is an example on how to do it:

```css
.vzb-my-component-or-tool {
    // default styles for component or tool
}

//responsiveness
&.small{
    .vzb-component-or-tool {
       // style your tool or component for small resolution
    }
}

&.medium, &.large {
    .vzb-component-or-tool {
       // style your tool or component for medium and large resolution
    }
}
```

#### Responsive Design with Javascript
This approach is useful for changing styles or behavior that can be done via CSS. Every time the size changes, the ```resize``` function is called in each tool or component. For example in ```bubble-chart``` component, size of each bubble depends on data and therefore can only be defined in Javascript. However it also scales according to the size of the screen, therefore the resize function can be used to solve this issue. Every component or tool has a method called ```getLayoutProfile``` which returns one of the profiles listed above, namely small, medium or large. In the example below we show that the maximum radius of each bubble varies according to the size of the screen:

```js
resize: function() {
   var maxRadius = (this.getLayoutProfile() === "large") ? 50: 30;
   ...
}
```

#### Hide components based on profiles
It is possible to hide components according to a size of a screen. For this, add specific configurations in the init function of your tool:

```js
this.profiles = {
    'default': {
        component1: true,
        component2: false,
        component3: true
    },
    'small': {
        component1: false,
        component2: true,
        component3: true
    }
};
```


#### Advanced Usage
It is possible to change Vizabi layout profiles or even extend them. For this, you need to go to ```base/layout.js``` and change or extend values of screen sizes in ```init``` function:

```js
this.screen_sizes = {
     small: {
        min_width: 0,
        max_width: 749,
     },
     medium: {
        min_width: 750,
        max_width: 969,
     },
     large: {
        min_width: 970,
        max_width: Infinity,
     }
};
```

***

##### [< Previous](https://github.com/Gapminder/vizabi/wiki/How-to-create-a-Vizabi-component) | [Next Page >](https://github.com/Gapminder/vizabi/wiki/Strings-and-translation)