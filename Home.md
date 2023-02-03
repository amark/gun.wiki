[![image](https://user-images.githubusercontent.com/67427045/172033183-04bdf055-d412-4aa3-84d3-76256f00445e.png)](https://youtu.be/oTQXzhm8w_8)

This wiki is where all the GUN website documentation comes from.

You can read it here or on the website, but the website has some special features like rendering some markdown extensions to create interactive coding tutorials.

Please feel free to improve the docs itself, we need contributions!
<br>

# Quickstart guides and tutorials - Start creating apps with GUN in a few lines

## General

[**GUN STARTER KIT + QUICKSTART INSTRUCTIONS + ARTIFICIAL INTELLIGENCE PAIR PROGRAMMING**](https://github.com/amark/gun/wiki/GunJS-Starterkit---Quickstart---Artificial-Intelligence-Pair-Programming)<br>

**INSTALLATION:** https://github.com/amark/gun/wiki/Installation<br>
**API:** https://gun.eco/docs/API<br>
<br>
**GETTING STARTED on GitHub Wiki** https://github.com/amark/gun/wiki/Getting-Started-(v0.3.x)<br>
**GETTING STARTED on GUN website (with interactive tutorials)** https://gun.eco/docs/

## React

**React Tutorial** https://github.com/amark/gun/wiki/React-Tutorial<br>
**React Video Tutorial** https://youtu.be/Rc2sIPDrX_k<br>
**React Native Tutorial** https://github.com/amark/gun/wiki/React-Native<br><br>

## Vue

**gun-vue development setup and p2p db tooling** https://youtu.be/4hpVRgVQvsY<br><br>

## Svelte

**Building a Decentralized Chat App using GUN.js and Svelte(2022)** https://dev.to/envoy_/building-a-decentralized-chat-app-using-gunjs-and-svelte-29h6<br>
**Svelte Tutorial** https://github.com/amark/gun/wiki/Svelte<br>
**Svelte Video Tutorial** https://youtu.be/J5x3OMXjgMc<br><br>

## Vite Bundler

**Vite** https://github.com/amark/gun/wiki/Vite
<br><br>

# How to run a node - Deploy a GUN relay server everywhere

#### GUN can be used in browsers, NodeJS, and [mobile](https://gun.eco/docs/React-Native).
<br>

## Basically
```
// server.js

const GUN = require('gun');
const server = require('http').createServer().listen(8080);
const gun = GUN({web: server});
```

### With require

```
// server.js

const http = require('http')
const Gun = require('gun')

// Uncomment for ES6, and remove requires above
// import http from 'http'
// import Gun from 'gun'

const server = http.createServer()

const host = 'localhost'
const port = 8080

var gun = Gun({
  web: server,
  peers: ['https://relayname.providername.com/gun']
})

server.listen(port, () => {
  console.log(
    'Server started on port ' + port + ' with /gun',
  )
  gun.get('test').on(data => console.log(data))
})
```

### Without require
If you want to use import instead of require, just update your package.json file with `"type":"module"` right after `"main":`<br>
Making your code ES6 makes life a lot easier when it comes to needing async/await.<br>
You can just await anywhere without needing an async function (but not inside constructors)
```
// server.js

import http from 'http'
import Gun from 'gun'

const server = http.createServer()

const host = 'localhost'
const port = 8080

var gun = Gun({
  web: server,
  peers: ['https://relayname.providername.com/gun']
})

server.listen(port, () => {
  console.log(
    'Server started on port ' + port + ' with /gun',
  )
  gun.get('test').on(data => console.log(data))
})
```


## Browser

https://github.com/amark/gun/wiki/Browser

## Node

https://github.com/amark/gun/wiki/Node---HTTP

## Server with basic example (gun in action)

https://github.com/amark/gun/wiki/Server-with-basic-example-(gun-in-action)

## 1-Click Deploy

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/amark/gun)

https://www.heroku.com/deploy/?template=https://github.com/amark/gun

## Local-Desktop-Gun-Relay-(Windows,-Linux,-MAC)

https://github.com/amark/gun/wiki/Local-Desktop-Gun-Relay-(Windows,-Linux,-MAC)

## Android

https://github.com/amark/gun/wiki/Android

## Raspberry Pi

https://github.com/amark/gun/wiki/RaspberryPi
<br><br><br>

# Tools

## FORM-GUN
#### A decentralized form handler with Gun for "static" JAMStack websites on a CDN. Plus "Svelte Compiler Tutorial with Gun"

https://github.com/worldpeaceenginelabs/FORM-GUN

## DONATE-DECENTRALIZE
#### Gun Relay Donation Tool - Taking the dev 1-click-deploy and turning it into a consumer 1-click deploy!

https://github.com/amark/gun/wiki/Gun-Relay-Donation-Tool