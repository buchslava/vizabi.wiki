####Cloning

In order to run vizabi locally, clone it to your machine.

```sh
git clone http://github.com/Gapminder/vizabi
cd vizabi
```

####Installing
This project uses npm, grunt and bower. Npm is the Node Package Manager, and you will need to have [Node.js](http://nodejs.org/) installed. After Npm is installed, run the following commands in the terminal:

```sh
npm install -g bower grunt-cli
npm install
bower install
```

####Running and Developing
We use grunt to build Vizabi. Development and Production modes are available ```grunt [dev|build]```.

In order to build the project in development mode, type the following.
```sh
grunt dev
```

Grunt will automatically start a local server and open the example pages in your browser at [http://localhost:9000/](http://localhost:9000/)

***

##### [< Previous](https://github.com/Gapminder/vizabi/wiki) | [Next Page >](https://github.com/Gapminder/vizabi/wiki/How-to-use-Vizabi)