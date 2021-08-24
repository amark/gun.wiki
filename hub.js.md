# lib/hub.js (server-side only)
### *Host your website on Gun !* 
The hub feature is an **optional feature** that allows you to watch a directory and upload all of its content on the database (only text files are supported for now).

## How to use it ? 
First, you must install [**`Chokidar`**](https://www.npmjs.com/package/chokidar). When it’s done, import [**`hub.js`**](https://github.com/amark/gun/blob/master/lib/hub.js) :
```js
const hub = require('gun/lib/hub'); // Classic 
// or
import hub from ‘gun/lib/hub’; // ES6’s way
// then
hub.watch(/* The path you want to watch. */)
```
