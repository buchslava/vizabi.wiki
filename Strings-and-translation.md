###Localization
Vizabi supports localization of text that appear in your visualization tools. In order to enable this feature, you need to set the current language and a ui_strings object in your Vizabi options object. The language is a simple string and follows [ISO 639-1](http://en.wikipedia.org/wiki/ISO_639-1) for langugae ID. The ui_strings is an object which includes language ID as the keys in which each string and its corresponsing translated text in that language is written:
```js
language: {
   id: "en",
   strings: {
      // English
      en: {
          "title": "Table Title",
      },
      // Portuguese
      pt: {
          "title": "Título da Tabela",
      },
      ...
   }
},
```
In order to use the feature, simply put your test inside the ```<% %>``` tag and as a parameter of ```t``` function:
```html
<div id="title"><%- t("title") %></div>
```
In case you set the current language to another one via ```setOptions("language", "new-language-id")```, Vizabi will update the strings according to the new change.


***

##### [< Previous](https://github.com/Gapminder/vizabi/wiki/Responsive-Design) | [Next Page >](https://github.com/Gapminder/vizabi/wiki/Data:-Option,-Source,-Readers-and-Data-Object)