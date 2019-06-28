# What is it?
This JavaScript module was written to choose from a list of possibles images' widths and load the best fitting image.

To render Responsive Images in the context of TYPO3 CMS with dynamic generated Images is not trivial. PlugIns and Content Elements could be placed anywhere on a page making it unpredictable which image width set to be rendered. Therefore you need further information by the users' browser. The main idea comes from [ericportis.com](http://ericportis.com/about/) with his article about [Srcset and sizes](http://ericportis.com/posts/2014/srcset-sizes/).

# Requirements
* You need jQuery 1.4.1+ .
* The _img_-element needs to be wrapped. This wrapper provides the required width on rendered state.
* A attribute **data-srcset** of _img_-element must exists. This attribute provides information of the possible widths and paths to the imageresources. This can be achieved by using our [ResponsiveImageViewHelper](https://github.com/xima-media/xm_tools/wiki/ResponsiveImageViewHelper).
* when finally rendered it should look like this:
```html
<figure>
    <img src="data:image/gif;base64,R0lGODlhAQABAAAAACH5BAEKAAEALAAAAAABAAEAAAICTAEAOw=="
         data-srcset="/path/to/picture-100.png 100w, /path/to/picture-340.png 340w, /path/to/picture-1024.png 1024w"
         alt="..."
         title="..."
    >
</figure>
```

# Installation & Usage
## as-is
1. [Include](https://docs.typo3.org/m/typo3/reference-typoscript/master/en-us/Setup/Page/Index.html#setup-page-includejs-array) [xm_tools.js](https://github.com/xima-media/xm_tools/blob/master/Resources/Public/JavaScript/xm_tools.js) with TYPO3

## with [Webpack](https://webpack.js.org/)
1. Install [exports-loader](https://github.com/webpack-contrib/exports-loader)
```
$ npm install exports-loader --save-dev
```
2. Require [xm_tools.js](https://github.com/xima-media/xm_tools/blob/master/Resources/Public/JavaScript/xm_tools.js) to import the _XIMA_-namespace into your entrypoint (or wherever you want at your webpack-structured files).
```js
var XIMA = require("exports-loader?XIMA!./typo3conf/ext/xm_tools/Resources/Public/JavaScript/xm_tools.js");
```

## Finally
Run the script:
```js
// jQuery-selectors (CSS-Selector-Syntax)
var wrapperSelector = 'figure'; // wrapper-element which defines the width an image should be rendered.
var imageSelector = 'img[data-srcset]'; // default

XIMA.api.responsiveImages.run(wrapperSelector, imageSelector);
```

or refresh your images:
```js
XIMA.api.responsiveImages.refresh();
```
**Remeber:** The refreshing will be triggered on every [resize](https://developer.mozilla.org/en-US/docs/Web/API/GlobalEventHandlers/onresize)-event.