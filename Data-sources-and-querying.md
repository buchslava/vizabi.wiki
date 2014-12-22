#### Data 
In Vizabi, data is represneted as an object inside options. 
```js
var options = {
        state:  {
        },
        data: {
            reader: 'reader-id',
            path: '[path-to-JSON-file-or-server]'
        },
        ...
};
```
#####Data source
Data source can be a local JSON file that contains the actual data or it can be an address to a server that returns such JSON object.

#####Data-reader
Data-readers are responsible for sending the request for data to a server or read the JOSN files locally. Currently, Vizabi has two data-readers: ```local-json``` which reads JSON files locally, and ```slow-local-json``` which is another implementation of ```local-json```, used specifically for a Vizabi tool called [Population by Age](https://github.com/kobylin/vizabi/tree/feature/population-by-age-chart).


####Query
In order to ask for data for each ```state``` your visualization is in, you need to query for data. We follow a simple query language, similar to SQL but for JSON. In most cases querying happens at base model level in a method called ```getQuery```. Since each separate model is an extension of the base model, ```getQuery``` can be overwritten at each model's level.





```js
var query = [{
             select: [
                 'geo',
                 'time',
                 'geo.name',
                 'geo.category', 
                  this.model.getState("indicator")
              ],
              where: {
                  geo: this.model.getState("show").geo,
                 'geo.category': this.model.getState("show")['geo.category'],
                  time: this.model.getState("timeRange")
              }
}];
```

In this example, we are showing countries which are the ones from ```show``` attribute of state within the ```timeRange``` that was set in the state. You can see that getting attributes from the state is done via ```model```.



***

##### [< Previous](https://github.com/Gapminder/vizabi/wiki/Strings-and-translation) | [# Home] (https://github.com/Gapminder/vizabi/wiki)