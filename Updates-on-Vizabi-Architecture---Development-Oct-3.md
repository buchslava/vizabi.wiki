##Understand how it's been so far

For a few releases, Vizabi has adopted a simple structure based on IIFEs (immediately invoked function expressions). Vizabi was basically a collection of concatenated IIFEs, in the following format:

```javascript
//component A
(function () {
  var root = this;
  var Vizabi = root.Vizabi;

  Vizabi.a = {
     coolFunction: function() {
        // ...
        // DO SOMETHING SUPER COOL HERE
     }
  };

}).call(this);

//component B
(function () {
  var root = this;
  var Vizabi = root.Vizabi;
 
  // b depends on a here
  var b = Vizabi.a.coolFunction();

}).call(this);
```

The build process took care of concatenating all files. No specific order was needed for component files, tools, models, and readers, but a specific order was required for files under `./src/base/`. And they also had to come before anything else. This approach was quite simplistic and easy to understand, but there were a few serious problems:

1. **The main problem: hard to understand module dependencies.** Base modules were supposed to be executed in a *very* specific order, but there was no annotation of dependency in the code. So, basically, I knew which order they were supposed to be and [made sure the build process followed the order](https://github.com/Gapminder/vizabi/blob/release/v0.8.1/gulpfile.js#L134). But it's hard to keep up with module dependencies ([as you can see in this picture](http://i.imgur.com/leGoZkr.png)) if it's not explicit in the code.

2. **All things end up being children of `Vizabi`**. Because the functions are self-contained and include no real dependency, there was one single parent object that pretty much hosted all resources the application: the global variable `Vizabi`. Whenever a shared resource was created, it was appended to the `Vizabi` object, so that every module could have access. For instance, `Vizabi.utils` methods are vastly used everywhere, so they had to "live" inside `Vizabi`, even though it's not the purpose of Vizabi to be a utility library. The bad side-effect is that everything had to be public.

3. **All things need to be registered**. Since nothing could be directly imported, every class had to be stored in an object to be retrieved later. This was done through identifier strings. E.g.: `Component.get('gapminder-buttonlist-dialog')` retrieves the `Dialog` component. The problem is: some classes are never used directly. For instance, the `Dialog` class is only used by other classes that extend it. It would be much better if it were local only.

4. **Loosely defined pattern, with lots of repetitions**. How many times did we have to write ```(function () { var root = this;  var Vizabi = root.Vizabi; /* ... */ }).call(this)```? `.call(this)` appears 85 times on [0.8.1's minified version](http://static.gapminderdev.org/vizabi/release/v0.8.1/dist/vizabi.min.js). Which means we're passing the window object around 85 times to different functions. Nothing that would kill performance, but still...

![Oh boy](http://memeguy.com/photos/images/finally-found-this-in-colour-enjoy-oh-boy-38809.gif)

##Time for a change: ES6 Modules come to rescue

This pattern is much nicer:

file ./base/events.js:
```javascript
var Events = function() {};

/* DO SOME THINGS */

export default Events;
```

file ./base/model.js:
```javascript
import Events from 'events';

var Model = Events.extend({
   init: function() { /* ... */ }
});

export default Model;
```

Every resource needed (dependency) is **imported**. Whatever the module provides is **exported**. The syntax is the [ECMAScript 6 modules final syntax](http://www.2ality.com/2014/09/es6-modules-final.html) and you can have a good introduction on how to write and use ES6 modules on [jsmodules.io](http://jsmodules.io/). It's quite simple actually. Usually you just import things like the example above. [Check out this example from our code](https://github.com/Gapminder/vizabi/blob/develop/src/base/layout.js#L1)

In the end, `Vizabi` is exported as a global variable, as before, but only what we choose to be public is accessible. Moreover, internal components and tools don't need to rely on the `Vizabi` object to share resources, they can simply import directly.

####More on how to import things

You _may_ import things with the full path to the file, with or without the `.js` extension:

```javascript
import Events from '../../base/events'; //file in a different folder
import CoolStuff from './my-cool-file';    //file in the same folder
```

Or, **better yet**, you can just type the file name and the build process will be smart enough to find it.

```javascript
import Events from 'events'; //the build process will find the correct file
```

For code readability and slightly quicker build, you can also give it a clue on where to find it by prepending one or more of its ascending folders:
```javascript
import Evts from 'base/events';
import stackDialog from 'dialogs/stack';
```

**We're using this last format the most at [the current develop branch at the time of this writing](https://github.com/Gapminder/vizabi/blob/372e74896a151c8b9c087ca215605395ebdb953d/src/tools/bubblechart/bubblechart.js#L1)**

###Benefits:

* **Dependency resolution:** no manual ordering of dependencies, less name conflicts.
* **Dependency readability:** It's super easy to know what depends on what. Just check the `import` statements.
* **Optimization:** the module system can intelligently bundle the code, discarding what's not necessary.
* **Code organization:** modules promote splitting the code up into smaller chunks, rather than dumping everything into the same file
* **Collaboration:** a module can even become it's own npm module. We can include other ES6 modules in the same way.

##Very Important FAQ

#####Is everything changed? Do I have to relearn Vizabi?
No. Not much changes. The major change is that instead of getting modules through the global `Vizabi` object like in `Vizabi.Component.get('treemenu')`, we prefer to import it explicitly with `import treemenu from 'components/treemenu'`. **That's all it is.** [See this example.](https://github.com/Gapminder/vizabi/blob/develop/src/tools/barchart/barchart.js#L5)

#####Can we still register classes?
Yes. The previous method still works, but now we prefer to register less things. Some are quite useful to register, though. [It's done here](https://github.com/Gapminder/vizabi/blob/develop/src/tools/bubblechart/bubblechart.js#L12).

#####Will the variables in modules become global after we generate the bundle `vizabi.js`?
No. `Vizabi` will be the only global variable. Everything is bundled in the build process in a single file in UMD format. [Check out how it vizabi.js looks after the build](http://static.gapminderdev.org/vizabi/feature/es6_module_loader/dist/vizabi.js) and also [the minified version](http://static.gapminderdev.org/vizabi/feature/es6_module_loader/dist/vizabi.min.js) 

#####Can we optimize file size?
There are some optimizations we can do with the new module loader. For instance, we can avoid `import * from 'utils'` and only import the actual used functions like `import { forEach, warn } from 'utils'`. Another cool thing is that if we create a specific build for `LineChart` only, for instance, all the other components that are not used will not be included in the final file. We are now at 263KB with 5 tools and. If we only include `LineChart` by only importing that one to `vizabi-gapminder.js`, we drop it to 182KB. And there are still a lot of things we can improve to continue to bring that number down.

#####Can I use other cool ES6 or ES6+ syntax?
No. For now, Vizabi still uses ES5 only. We have a lot of code, multiple people working, and we need to keep the ball rolling. The only ES6 syntax we're using is the module loader. We'll get better and better, step by step, together :)

![ES6 Please](http://i.imgur.com/cIAb8eO.jpg)

##Other small changes

####Renamed `*-tool.js` files
To simplify importing, `bubblechart/bubblechart-tool.js` became `bubblechart/bubblechart.js`. This is true for all tools

####Renamed other files
Please don't use dashes '-' to name files under `/components`, `/models`, `/readers`. Prefer `camelCase`, `snake_case` or just `lowercase`. Some files like `axes-mc.js` were renamed (this one became `axesmc.js`). All readers were also renamed to `csv`, `json`, `inline` and `waffle`: The reason is that the build process is generating useful `_index` files that help importing multiple components with a single `import` command. And javascript doesn't accept `-` as part of variable names. E.g. from `mountainchart.js`:

```javascript
import {
  timeslider,
  buttonlist,
  datawarning
}
from 'components/_index';
```

####Removed subfolder 'components/_gapminder'.
Now components are just under the folder `components/`. No subfolder `_gapminder/`. Why? There was just no point in having that extra level, since all components were in the same folder.

####Plugins are now helpers
'plugins/' became 'helpers/'. Helpers are just extra modules that we include (they can be d3 plugins or not). `Vizabi.Helpers` doesn't exist anymore.

E.g. on `bubblechart-component.js`: 

```js
import axisSmart from 'helpers/d3.axisWithLabelPicker';

/* ... */ 

this.xAxis = axisSmart();
```

####Custom build is moved
`./vizabi-custom/gapminder.js` became './vizabi-gapminder.js`. Maybe we should remove the `-` here too to maintain consistency... Let's see.

##What now?
Check out the code. Report any bugs. Help fix them and improve it :)

##More questions?
Please post an issue, post to Slack or send an email.