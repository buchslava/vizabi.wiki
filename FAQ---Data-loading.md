##How do I preload external data to my component or tool?
#####**Short answer:** Using the `preload` method of the `Component` class

Sometimes it is useful to preload data to a component or tool, read a file, or simply execute something important before anything else is triggered.

In order to load external data, you should use the `preload` method in the component or tool. This method will be executed before any other queries are sent out from the models. It receives a `promise` as the first argument and you need to call `promise.resolve()` when the data is loaded correctly, or `promise.reject` is an error occurs.

**Example in component**:

```javascript
Vizabi.Component.extend('my-component', {
    init: function (config, context) {
      ...
    },
    
    //preload method is used to preload data in any component or tool
    preload: function(promise) {
      //just getting some data from a RESTful API
      utils.get("http://jsonplaceholder.typicode.com/posts/", {}, function(data) {
        console.log(data); //do whatever you want with the data
        promise.resolve(); //resolve the promise to finish
      }, function() {
        promise.reject("Could not load posts"); //reject if error
      }, true);

    },
    ...
});
```