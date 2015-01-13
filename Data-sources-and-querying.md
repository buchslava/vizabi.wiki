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

####Vizabi API
#####Query Stats 
Here is an example of a query that selects all the dimensions from a waffle:
```js
var query = {
       [{
          "SELECT": ["*"],
          "WHERE": {"dimension": [‘*’]},
          "FROM": "nameOfWaffle"
       }],
       "lang": "en"
};
```

#####Query Indicators
Here is an example of a query that is made to get indicators of some entities in a tool:
```js
var query = [{
             "SELECT":[
                 "geo",
                 "geo.name",
                 "time",
                 "geo.region",
                 "lex",
                 "gdp",
                 "pop"
            ],
            "WHERE":{
                "geo":["world"],
                "geo.category":["planet"],
                "time":["1990-2012"]}}],
            "language":"en"
            }
}];
```

In this example, we are selecting identifier, name and region of entities with ```world``` as their dimension and ```planet``` as their category which they have data from 1990 to 2012 for indicators ```lex```, ```gdp``` and ```pop```. In addition, as it can be seen, the response will come with English localized language texts.



### Data objects
After receiving data back from the model, we suggest that you keep it in a structure close to the following to enforce similarity among different tools and components in Vizabi:
```js
this.data = [{
      "geo": "swe",
      "name": "Sweden",
      "region": "eur",
      "category": ["country"],
      "values": [
        { "time": "1990", "gdp": "65468" },
        { "time": "1991", "gdp": "65468" },
          ...
       ]
 }, 
 ...];
```
***

##### [< Previous](https://github.com/Gapminder/vizabi/wiki/Strings-and-translation) | [# Home] (https://github.com/Gapminder/vizabi/wiki)