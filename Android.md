# You can easily run NodeJS apps on an Android phone with Termux

Termux is an Android terminal emulator and Linux environment app that works directly with no rooting or setup required. A minimal base system is installed automatically - additional packages are available using the APT package manager.

APK: https://f-droid.org/en/packages/com.termux/

# Setup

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

# Make your mobile gun server available from the outside.

https://www.noip.com/integrate/request (free user account neccessary)

# Use cases

#### Decentralized database/storage server

You can use it to collect data 24/7 with your mobile from a subscribe form, or customer/user chat, or whichever datasource, which is on your static website on a CDN.<br>
Without the need for any DynDNS service or centralized back-ends! Without the need to stay 24/7 online with your phone!

![image](https://user-images.githubusercontent.com/67427045/172037252-54ac7e41-520d-423d-afbc-6513430bcffc.png)

#### Decentralized STUN server

![image](https://user-images.githubusercontent.com/67427045/172065526-e83b3101-78a5-441b-a3e0-00d4b6493b35.png)

#### Gun emailserver

On your mobile. by by classic email provider! (take a look on Cloudflare Email Routing https://developers.cloudflare.com/email-routing/)

feel free to add more use cases...