There were some updates today related to Vizabi's development environment and workflow, including changes in folder names and dependencies.

##How to update

**This guide assumes you have a working version of Vizabi project running and that you are using the terminal** (Test that running `grunt dev`)

Go to the root folder of Vizabi and follow the following steps to update to the latest changes:

1 - Pull the latest changes (using terminal or your git client):
```bash
git pull
```

2 - Delete the folders `node_modules`  and `lib` (using terminal or just dragging to trash bin)
```bash
rm -rf node_modules
rm -rf lib
````

3 - Update your version of node 
Mac/Linux
```bash
sudo npm cache clean -f
sudo npm install -g n
sudo n stable
````
Windows  
Uninstall the old node.js  
Download and install node from the official site https://nodejs.org/en/  

4 - Check if your version of node is correct.
```bash
node -v
#it should print v 4.0.0
````

5 - Install gulp task runner
```bash
npm install --global gulp
````

6 - Install dependencies (this needs to be run in Vizabi folder)
```bash
npm install
bower install
````

if `npm install` doesn't work, try `sudo npm install`

7 - Run project
```bash
gulp
````

Same as `gulp dev`. Notice that **grunt** is no longer supported

##What actually changed

- Gulp instead of Grunt (and one `gulpfile.js` instead of multiple files under `grunt/*`)
- All generated files and now under `build/`
- The source for preview pages is not located under `./preview_src/` anymore, but under `./preview/`
- Preview pages do not use the framework Assemble.io anymore. It uses [Jade](http://jade-lang.com/) templating instead, which simplifies learning.