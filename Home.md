![image](https://user-images.githubusercontent.com/67427045/172033183-04bdf055-d412-4aa3-84d3-76256f00445e.png)

This wiki is where all the GUN website documentation comes from.

You can read it here or on the website, but the website has some special features like rendering some markdown extensions to create interactive coding tutorials.

Please feel free to improve the docs itself, we need contributions!
<br>

# Quickstart guides - Start creating apps with GUN in a few lines
<br>

**INSTALLATION:** https://github.com/amark/gun/wiki/Installation<br>
**API:** https://github.com/amark/gun/wiki/API<br>
<br>
**GETTING STARTED on GitHub Wiki** https://github.com/amark/gun/wiki/Getting-Started-(v0.3.x)

**GETTING STARTED on GUN website (with interactive tutorials)** https://gun.eco/docs/
<br><br>

# How to run a node - Deploy a GUN relay server everywhere

#### GUN can be used in browsers, NodeJS, and [mobile](https://gun.eco/docs/React-Native).
<br>

## Basically
```
const GUN = require('gun');
const server = require('http').createServer().listen(8080);
const gun = GUN({web: server});
```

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
<br>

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

<br>

## Server with basic example (gun in action)

Start a new repo:

```
// server.js

;(function(){
  var gun = require('gun/examples/http');
  if(!gun.back){ return } // http example auto spawns subprocess

  var fs = require('fs');
  var server = gun.back('opt.web');
  var route = server.route = {}

  fs.readdir('./route', function(err, dir){
      if(err || !dir){ return }
      dir.forEach(function(file){
          if(!file){ return }
          route[file.split('.')[0]] = require('./route/'+file);
      });
  });
 
// with this line you can type a message on http://localhost:8765/basic/paste.html and check if the server works.
  gun.get('test').on(data => console.log(data))

}());
```

-npm gun

-npm start
<br><br>

## Check if the server works

![image](https://user-images.githubusercontent.com/67427045/172033890-7fa3cf13-32ea-473a-a7d7-dcdff46de349.png)
![image](https://user-images.githubusercontent.com/67427045/172033963-8d3ab3a0-a2b8-4dc1-bf01-91682e14a662.png)
<br>

## 1-Click Deploy

https://www.heroku.com/deploy/?template=https://github.com/amark/gun

## Local-Desktop-Gun-Relay-(Windows,-Linux,-MAC)

https://github.com/amark/gun/wiki/Local-Desktop-Gun-Relay-(Windows,-Linux,-MAC)

## Android

https://github.com/amark/gun/wiki/Android

## Raspberry Pi

https://github.com/amark/gun/wiki/RaspberryPi

## Gun Relay Donation Tool - Taking the dev 1-click-deploy and turning it into a consumer 1-click deploy!

https://github.com/amark/gun/wiki/Gun-Relay-Donation-Tool