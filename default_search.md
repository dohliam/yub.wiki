# Making yub.js your default search engine

Below are step-by-step guidelines for making yub.js your default search engine in your favourite browser.

## Chrome
* Go to Settings > Search > Manage Search Engines...
* Under the section __Other search engines__, add the name and URL of the yub.js site you want to use, for example:
  * _Name_: `yub.js`
  * _Keyword_: `y`
  * _URL with %s in place of query_: `https://dohliam.github.io/yub/?%s`
* Hover over the newly-added entry for yub.js and click on the blue _Make default_ button
* You're done!

## Firefox
* As of Firefox 23, the ability to easily specify arbitrary search engines to use as default in Firefox has been removed, and users are being encouraged to use keyword searches and OpenSearch plugins instead. (For details on this, see [Issue #3](/dohliam/yub/issues/3).)

Yub.js comes with a sample OpenSearch plugin that allows for auto-discoverability in Firefox. This will work out-of-the-box if you want to use [the official yub.js homepage](https://dohliam.github.io/yub/) as your default search engine. To change the default to a different installation of yub.js, see the section below on _Customizing the OpenSearch plugin_.

### Adding yub.js to the Firefox Search Bar
* Visit https://dohliam.github.io/yub/ in Firefox
* Click on the __Search Bar__ (i.e. the small bar with a magnifying glass icon to the right of the Address Bar)
* Press the `down` arrow on your keyboard to open the Search dropdown
* At the bottom of the dropdown, there should be an option to `Add "yub.js"` (just above "Change Search Settings")
* Click on `Add "yub.js"` to add yub.js to the list of search engines
* Now go into "Change Search Settings" and under __Default Search Engine__ select "yub.js"
* You're done!
