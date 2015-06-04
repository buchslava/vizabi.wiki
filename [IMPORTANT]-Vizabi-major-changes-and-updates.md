## How to read/write this:

Write the date, the title of the change linked to the merge commit, and description on what has changed and how developers should adapt their code to the latest changes. **Only do it for major updates that affect what other people's work and only when they're merged to `develop`**


##4 Jun 2015 - [v0.5 Released](https://github.com/Gapminder/vizabi/releases/tag/v0.5)


##18 Feb 2015 - [Validation function](https://github.com/Gapminder/vizabi/commit/d6d0642c0dbf2f4ea734c583d52ddabb84832aab)

####Description  
This merge includes:
- Validation is simplified (no need to use `set`) [Example](https://github.com/Gapminder/vizabi/blob/d6d0642c0dbf2f4ea734c583d52ddabb84832aab/src/models/size.js#L31)

####What you have to change  
- In tools, the method `toolModelValidation` should be renamed to `validate`. It does not receive model as a parameter. Instead, you can access it with `this.model` (which is more intuitive) [Example](https://github.com/Gapminder/vizabi/blob/d6d0642c0dbf2f4ea734c583d52ddabb84832aab/src/tools/_examples/bubble-chart/bubble-chart.js#L44)

##17 Feb 2015 - [Testing and multi dimensions](https://github.com/Gapminder/vizabi/commit/cae456e251a21b0bd9278bbf173eb3ab54b1c049)

####Description  
This merge includes:

- Basic automated testing. You may write tests under the folder `spec` and run them with `grunt test:dev` (for browser) or `grunt test` (PhantomJS, terminal only). See [running example here](http://static.gapminderdev.org/vizabi/develop/test.html)
- Multi dimensional support. See [example here](http://static.gapminderdev.org/vizabi/develop/preview_pages/_examples/multi-dimensional.html)

####What you have to change  
- Remove `'data'` and `'languages'` from `hook_to` from state. [Check this example](https://github.com/Gapminder/vizabi/blob/develop/preview_pages/_examples/bubble-chart.html#L206)
- Write tests for your examples (if you want to take advantage of the benefits of it). See [how](https://github.com/Gapminder/vizabi/blob/develop/spec/preview_pages/_examples/bubble-chart-spec.js) and [read more about jasmine](http://jasmine.github.io/2.2/introduction.html).

##28 Jan 2015 - [Major events fixed and other model adjustments](https://github.com/Gapminder/vizabi/commit/13d644236c654a241533ffe7b27dd7ecaaeb34ac)

####Description  
This merge includes:

- hook_to attribute mandatory in state
- the keyword "use" was replaced with "hook" in this version (but beware: it will be changed again soon)
- possible to load external data without using hooks or data readers
- fixes to some serious events issues, 'ready' is now being called correctly and the method `modelReady` is logically equivalent to ready and change (being called in either one of those) (see Issues #50 #51 #54 #58 #32) 
- models and hooks have a type and components expect models of specific types
- easier to debug using Google Chrome's timeline (with Vizabi events being recorded)
- The event `load_end` does not exist anymore. Only `ready`, when all data is ready to be used.

####What you have to change  

1. Your hooks *must* contain the attribute `hook_to` specifying what your hooks are being connected to. See example [here](https://github.com/Gapminder/vizabi/blob/develop/preview_pages/_examples/bubble-chart.html#L206). If the `hook_to` array is valid for all hooks at the same level or below.
2. Your hooks *must* contain the attribute `hook` instead of `use`. See example [here](https://github.com/Gapminder/vizabi/blob/develop/preview_pages/_examples/bubble-chart.html#L210). Beware that these names may change again soon, but for now, your tool will break with the word "use"
3. In your component, the method `modelReady` will execute every time there is a `change` or `ready` event in the model. If you want something to be specifically executed at one of those times or after any other event, you need to use `this.model_binds` in the init method. See example [here] (https://github.com/Gapminder/vizabi/blob/develop/src/components/_gapminder/timeslider/timeslider.js#L80). For a more thorough discussion, see [here] (https://github.com/Gapminder/vizabi/issues/51#issuecomment-71862603)
4. Your component expects models of a certain type in most cases, declared in `this.model_expects` in the init method. Before, it was a simple array of strings. Now, it's an array of objects. You may also give the submodels any name you want and the necessary mapping of names and events will be automatically done. See example [here](https://github.com/Gapminder/vizabi/blob/develop/src/components/_examples/bubble-chart/bubble-chart.js#L22).
5. You need to delete the folder `data_waffles`. Waffle files are in `local_data/waffles`
6. You may load external data in the `toolModelValidation` method independently from hooks and Vizabi readers. See example [here](https://github.com/Gapminder/vizabi/blob/develop/src/tools/_examples-data-loading/data-loading-1-file/data-loading-1-file.js#L43) of a tool that loads data independently.

----

##14 Jan 2015 - [Interpolation introduced](https://github.com/Gapminder/vizabi/commit/3b42ea226c22e6b21fb7d6a4e5ae07e09d9d3bdc)

####Description  
Real-time interpolator has been added to model.js getValue().  
No prefill solution has been added yet (that will do for now and we'll see if we need more)

####What you have to change  
Interpolation requires the animatable variable (in our cases time) to be interpolatable. So whenever there is "time" in the dataset, it should be a Date object. No time as strings '1997' anymore. Your tools might need a minor adjustment, like removing Date to string conversion:  
replace this     
`d3.time.format(this.model.time.formatInput)(this.model.time.value);`  
to just this  
`this.model.time.value;`

update: for example, see how i updated a mountain chart tool (mountain.js) to support interpolation [here]
(https://github.com/Gapminder/vizabi/commit/052ef23c8f9cde548486e8205b8df183f1963b27). 
The change is just 2 lines of code