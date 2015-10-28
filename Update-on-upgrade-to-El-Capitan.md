If you use Mac OS X and upgrade your OS to the latest "El Capitan", you'll need to reinstall the necessary Ruby Gems in order to continue to run `gulp` to develop Vizabi.

However, if you try to install normally using `gem install sass`, for instance, an error will be thrown.

Instead, **install using the following commands**:

```bash
sudo gem install sass -n/usr/local/bin
sudo gem install scss-lint -n/usr/local/bin
```

If you prefer not to use `sudo`, check out alternative solutions below:
Solution source: http://stackoverflow.com/questions/31972968/cant-install-gems-on-macos-x-el-capitan


After that you can continue using `gulp` normally.