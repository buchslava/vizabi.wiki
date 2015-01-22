In Vizabi, we follow [Git Flow](http://nvie.com/posts/a-successful-git-branching-model/). It is utterly important that you make yourself familiarized with this process before your start contributing to Vizabi to avoid confusion. After that and in order to contribute to Vizabi project, follow the procedure below:

* Go to [https://github.com/Gapminder/vizabi/](https://github.com/Gapminder/vizabi/) and Fork the repo under your Github username (not the Gapminder's Organizational Github account). For that, click on the _Fork_ button on the top-right corner:

![](https://help.github.com/assets/images/help/repository/fork_button.jpg)

* Clone the forked repo in your local machine:

          git clone https://github.com/YOUR-USERNAME/vizabi/

* Work on your version locally, change code as you are asked or if you have any suggestion to our library. Commit and Push to your forked version, only. 

* If you wanted to ask your code to be looked upon or considered, create a_ pull request_. For that, click on the following icon:![](http://s4.postimg.org/tr60cixyl/Screen_Shot_2014_10_20_at_15_09_07.png)

A page showing list of changes in your fork will be shown, you can create your pull request and add discussion notes to it that describes or comments on your changes.


_NOTE:_ From time-time, it is considered a best practice to update your local fork with the latest code from the original repository. In order to do so:

* Add an upstream and set it to Vizabi original repository:

        git remote add upstream https://github.com/gapminder/vizabi/

Check if you successfully added the `upstream` by running ```git remote -v````.

* Get the latest update:

        git fetch upstream

* Merge the new changes into master:

        git merge upstream/master

***

##### [< Previous](https://github.com/Gapminder/vizabi/Vizabi-Dictionary) | [Home](https://github.com/Gapminder/vizabi/wiki/)