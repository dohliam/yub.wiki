# yub.js skins gallery - add your custom css skins here!

If you have designed a custom skin for yub.js, add your css (and optionally a screenshot) below. Skins are extremely easy to make and usually just involve tweaking a couple of lines of css (as you can see from the example below for the [terminal skin](https://github.com/dohliam/yub/blob/master/css/terminal.css) included with yub.js). Of course you, can also get much fancier if you like. The sky's the limit.

To see an example of a skin using a background image, take a look at [mountainlake](https://github.com/dohliam/yub/blob/master/css/skyline.css).

## Example - terminal skin (`terminal.css`)

### screenshot

![terminal skin screenshot](http://imgur.com/v6RhFwG.jpg)

### code

```css
      body {
        background-color: #141414;
        font-size: large;
        font: 0.8em 'Andale Mono', Consolas, 'Courier New';
        color: #63de00;
      }
      h2 {
        color: #63de00;
        font: 72px 'Andale Mono', Consolas, 'Courier New';
        margin-top: auto;
        margin-bottom: auto;
      }
      h3 {
        color: #63de00;
        margin-top: auto;
        margin-bottom: 25px;
      }
      input[type=text] {
        background-color: #141414;
        border-style: none none solid none;
        color: #63de00;
        border-color: #63de00;
        border: 0px 4px 0px 4px;
        padding: 1px 6px 1px 6px;
      }
      input[type=submit] {
        background-color: #141414;
        border-style: none;
        color: #63de00;
        border-color: #63de00;
        border: 0px 4px 0px 4px;
        padding: 1px 6px 1px 6px;
      }
      .small {
        font-size: small;
      }
      .grey {
        color: #63de00;
      }
      #create input[type=text] {
        color: gray;
        font-style: italic;
        padding: 1px 6px 1px 6px;
      }
```
