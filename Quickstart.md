In order to run vizabi locally, clone it to your machine.

```sh
git clone http://github.com/Gapminder/vizabi
cd vizabi
```

This project uses npm, grunt and bower. Npm is the Node Package Manager, and you will need to have [Node.js](http://nodejs.org/) installed. After Npm is installed, run the following commands:

```sh
npm install -g bower grunt-cli
npm install
bower install
```

In order to build the project in development mode, type the following.
```sh
grunt dev
```

> Available build options: grunt [dev|build]

*If you omit the option dev, the project will be built in the dist folder, but will not run on a local server*

You should now see the examples page in your browser

### [< Previous](https://github.com/Gapminder/vizabi/wiki) | [Next Page >](https://github.com/Gapminder/vizabi/wiki/How-to-use-Vizabi)