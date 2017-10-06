# JQuery:
## npm package:
* Install JQuery:
```bash
npm install --save jquery
```
* Import to our file:
```javascript
import * as $ from 'jquery'
```
## CDN:
* Import library in `index.html`:
```html
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
```
* Declare $ variable at top of any file where we want to use it:
```javascript
declare let $: any
```
# lodash, underscore,...
_Same as JQuery_

**Note that when using a library through CDN, we can not test our code because of `Reference error`**