![image](https://user-images.githubusercontent.com/67427045/172033183-04bdf055-d412-4aa3-84d3-76256f00445e.png)

This wiki is where all the GUN website documentation comes from.

You can read it here or on the website, but the website has some special features like rendering some markdown extensions to create interactive coding tutorials.

Please feel free to improve the docs itself, we need contributions!
<br>

# Quickstart guides - Start creating apps with GUN in a few lines

**INSTALLATION:** https://github.com/amark/gun/wiki/Installation<br>
**API:** https://github.com/amark/gun/wiki/API<br>
<br>
**GETTING STARTED WIKI:** https://github.com/amark/gun/wiki/Getting-Started-(v0.3.x)

**GETTING STARTED DOCS** https://gun.eco/docs/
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
```
<script src="https://cdn.jsdelivr.net/npm/gun/gun.js"></script>
<script>
gun = GUN(); // your code here
</script>
```

## Node.js

Here is a simple gun relay server.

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