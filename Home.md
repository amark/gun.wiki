[![image](https://user-images.githubusercontent.com/67427045/172032889-85f8a8cf-7796-4664-9cdd-d46afba45d71.png)](https://youtu.be/oTQXzhm8w_8)

This wiki is where all the GUN website documentation comes from.

You can read it here or on the website, but the website has some special features like rendering some markdown extensions to create interactive coding tutorials.

Please feel free to improve the docs itself, we need contributions!

# Quickstart guides - Start creating apps with GUN in a few lines

**GETTING STARTED WIKI:** https://github.com/amark/gun/wiki/Getting-Started-(v0.3.x)

**GETTING STARTED DOCS** https://gun.eco/docs/

**INSTALLATION:** https://gun.eco/docs/Installation

**API:** https://gun.eco/docs/API

# How to run a node - Deploy a GUN relay server everywhere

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