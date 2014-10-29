*Note*: This guide explains how you set up your environment to develop Vizabi. If you just want to use Vizabi, skip this chapter and [move on](https://github.com/Gapminder/vizabi/wiki/How-to-use-Vizabi)  

*Note*: You can watch the screencast on [How to Get Started with Vizabi](http://vimeo.com/107568568) (performed on Linux).  


####Cloning
In order to run vizabi locally, clone it:

```sh
git clone https://github.com/Gapminder/vizabi
cd vizabi
```

I you don't know what these lines mean then install GitHub client [for Windows](https://windows.github.com/) or [for Mac](https://mac.github.com/). Then return to [Vizabi page on Github](https://github.com/Gapminder/vizabi/) and press `Clone in desktop` button to the left. The installed GitHub client should ask you where to put the files and then automatically proceed with cloning:  

<img src="https://help.github.com/assets/images/help/repository/clone_in_mac.jpg" alt="" height="100"/>
<img src="http://angieskazka.github.io/quickstart-images/11.png" alt="" height="100"/>
<img src="http://angieskazka.github.io/quickstart-images/12.PNG" alt="" height="100"/>

####Dependencies
Vizabi depends on [Node](http://nodejs.org/), [Bower](https://github.com/bower/bower), [Grunt](https://github.com/gruntjs/grunt), and [SASS](http://sass-lang.com/).  
*Bower depends on [mySysGit](http://git-scm.com/downloads)*  
*SASS depends on [Ruby](https://www.ruby-lang.org/) and [RubyGems](https://rubygems.org/pages/download).*  
All dependencies together take around 100 MB of disk space.

**Node** is a platform for building network applications. [Install it](http://nodejs.org/) first. When done you will be able to use the included Node Package Manager (npm) to install Bower and Grunt. You can verify the installation by opening command line (in any folder) and checking the version, like this:
  
<img src="http://angieskazka.github.io/quickstart-images/21.PNG" alt="" style="width: 400px; border: 1px solid lightgrey"/>

**Bower** is a package manager that will sort out all the libraries that are needed for vizabi. Type in the command line (again, in any folder, since the key -g means global installation):

```sh
npm install -g bower
```

*Note:* You may need to use sudo (for OSX, nix, BSD etc) or run your command shell as Administrator (for Windows) to do this.  
*Note:* You can check the success by running `bower -v`. Should get the version code.

**Grunt** is the Javascript task runner, which would automate the boring things like compiling SASS, building the app and updating your browser window when you save the code. It can also be installed with npm (again, globally):

```sh
npm install -g grunt-cli
```

*Note:* You may need to use sudo (for OSX, nix, BSD etc) or run your command shell as Admin (for Windows).  
*Note:* Now, if you type `grunt` it will return `grunt-cli: The grunt command line interface. (v0.1.13)` and complain that there is no Gruntfile. That's correct.

**Ruby and Ruby Gems** are needed for using SASS (see later). Ruby is the language and Ruby Gems is the package manager for it

* Install Ruby, [easy windows installer](http://rubyinstaller.org/downloads/) or [OSX, Linux and fancy Win installs](https://www.ruby-lang.org/en/installation/) 
	* Watch out! The newest versions may be unstable. Pick Ruby 1.9.3-p545 to be on the safe side
	* On Windows make sure you check "Add Ruby executables to the path"  
	.<img src="http://angieskazka.github.io/quickstart-images/22.PNG" alt="" style="width: 300px; border: 1px solid lightgrey"/>

* [Install Rubygems](https://rubygems.org/pages/download)
	* Download zip file, unpack, run setup.rb, wait untill the command line window prints many lines and disappears
	* You may need admin/root privilege

**SASS** adds superpowers to CSS: variables, nesting, importing and [more](http://sass-lang.com/guide). You install SASS using Rubygems. Restart your command line window (since you have just installed Ruby and it needs to get visible) and run:

```sh
gem install sass
```

*Note:* This will install SASS globally and can be run from any folder  
*Note:* You can check the success by running `sass -v`. Should get the version code.


####Setting up
Now that you have all Vizabi's dependencies in place, you can set up Vizabi.
Go to Vizabi directory, where you have cloned it earlier, and run the following commands in the terminal:

```sh
npm install
bower install
```

*Note:* You may need to run ```npm install``` with *sudo*.  
*Note:* Look what you got in the response. If you got "ENOGIT" error, see [troubleshooting section](https://github.com/Gapminder/vizabi/wiki/Quickstart-%E2%80%94-simplified,-windows-included#running-and-developing)

####Running and Developing
We use grunt to build Vizabi. You can run Vizabi for Development or Production: ```grunt [dev|build]```.

In order to run the project in development mode, go to Vizabi folder in your command line and type the following:
```sh
grunt dev
```
With this, Grunt will automatically start a local server and open the example pages in your browser at [http://localhost:9000/](http://localhost:9000/). You can see the list of data visualization examples . Vizabi support Grunt tasks such as ```watch```, ```copy``` to ease development in this mode.

In order to build the project, type the following:
```sh
grunt build
```

You can find the build output under ```dist/```.

####Troubleshooting
When doing `bower install`:

If you got "ENOGIT" error, see [troubleshooting section](https://github.com/Gapminder/vizabi/wiki/Quickstart-%E2%80%94-simplified,-windows-included#running-and-developing)
```sh
bower ENOGIT        git is not installed or not in the PATH
```
Then install (or reinstall) [mySysGit](http://git-scm.com/downloads). While doing that on Windows check that you choose `Use Git From Command Prompt`:

<img src="http://angieskazka.github.io/quickstart-images/20.PNG" alt="" style="width: 300px; border: 1px solid lightgrey"/>

When done, restart the common line for changes to take action and run again `bower install`. If you still get errors, check that your internet connection is not disturbed by proxies, firewalls and such.

***

##### [< Previous](https://github.com/Gapminder/vizabi/wiki) | [Next Page >](https://github.com/Gapminder/vizabi/wiki/How-to-use-Vizabi)