####Cloning
In order to run vizabi locally, clone it:

```sh
git clone http://github.com/Gapminder/vizabi
cd vizabi
```

##Dependencies
Vizabi depends on [Npm](https://github.com/npm/npm), [Bower](https://github.com/bower/bower) and [Grunt](https://github.com/gruntjs/grunt). 

**Npm** is a package manager for [Nodejs](http://nodejs.org/) and therefore requires [Node.js](http://nodejs.org/) to be installed. Here is a tutorial to install Node: [Installing Node.js via Package Managers](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager). 

**Bower** is a package manager and you can install it with npm:

    $ npm install -g bower

**Grunt** is the Javascript task runner and can also be installed with npm:

    $ npm install -g grunt-cli

Now that you have all Vizabi's dependencies in place, you can install Vizabi.


####Installing
run the following commands in the terminal:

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