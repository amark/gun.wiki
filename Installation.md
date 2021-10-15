GUN can be used in browsers, NodeJS, and [mobile](./React-Native).

## Browser

### Script

The easiest way is to just add GUN into your HTML:

```html
<script src="https://cdn.jsdelivr.net/npm/gun/gun.js"></script>
<script>
gun = GUN(); // your code here
</script>
```

### Require

If you are using **Webpack** or other build tools, first follow the [npm](#node) install, then add this to your browser code:

```javascript
const GUN = require('gun/gun');
```

### Import

Same as with `require`, but using the latest ES6 syntax:

```javascript
import GUN from "https://cdn.skypack.dev/gun";
```

## Node

First you need to install GUN with NPM or other via the command line:

$`npm install gun`

> **Note:** If you don't have [node](http://nodejs.org/) or [npm](https://www.npmjs.com/) installed, [read this](https://docs.npmjs.com/getting-started/installing-node).

Then add this to your server code:

```javascript
const GUN = require('gun');
```

> Note: GUN comes with many default NodeJS adapters for storage and networking. If you do not want these, just do `require('gun/gun')` instead.

### HTTP

We recommend using a 1-click [deploy](https://github.com/amark/gun#deploy) instead, or running `npm start` inside of your local GUN repo. However, if you want to install GUN to an existing HTTP server, just pass it the server instance:

```javascript
const server = require('http').createServer().listen(8080);
const gun = GUN({web: server});
```

Please see the [HTTP(S) example](https://github.com/amark/gun/blob/master/examples/http.js), or **Express** in the same folder.

Or using --experimental-modules in NodeJS might make `import GUN from './node_modules/gun/lib/server.js'` work.

### Next up?

 - Try out the [Hello World](Hello-World).
 - Watch the 2 minute [Crash Course](Crash-Course)?
 - Hands-on learn answers to all your questions in [THE INTERACTIVE TUTORIAL](Todo-Dapp)!