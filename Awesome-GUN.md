# ✨Awesome Gun✨
[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> [GUN](https://github.com/amark/gun) is a realtime, decentralized, offline-first, graph protocol to sync the web.
**Guide Last Updated**: 4/5/2024; _Added Gustav's Guide, Bullet-Catcher, Gun-Vue again, Oshu-Gun, Buns And Guns, new Gun Azure Adapter_

- [GUN Guides](#gun-guides)
- [Apps](#apps)
- [Plugins / Helpers](#plugins--helpers)
- [Framework Integrations](#framework-integrations)
- [Alternative Implementations](#alternative-implementations)
- [Storage Adapters](#storage-adapters)
- [Deployment](#deployment)

---

## GUN Guides
### Written Guides
- [Gustav Corpas' take: Decentralized Database Mastery: A Unified Guide from Basics to Advanced with gunDB](https://gustavcorpas.medium.com/a-beginners-guide-to-decentralized-database-programming-with-gundb-c009d77207ad) - Series Began, Jan 5th 2024; Intro to GUN, Graph Nodes, and Decentralized Systems
### Alternate Javascript Engine
- [BUNS and GUNS by JamesGibson14](https://github.com/jamesgibson14/bunsAndGuns) [James Gibson](https://github.com/jamesgibson14/)'s use of BUN for JS Runtime for GUN
### Permissions Systems
- [Bullet Catcher by zrrzzt](https://github.com/zrrrzzt/bullet-catcher); By [Geir Gåsodden](https://github.com/zrrrzzt) "Restrict Put on GUN"; Create an inline reject/accept policy framework for changes to GUN DB Graphs, outside of Certificates (see Gustav's guide)
- [Gun-Restrict by zrrzzt](https://github.com/zrrrzzt/gun-restrict-examples) by [Geir Gåsodden](https://github.com/zrrrzzt), Run GUN server with three methods of access: to GUN server directly, Authenticated Service Port, and Public Service Port
### Framework Implementation Libraries
- See _*Gun-vue*_, as demonstration and Vue framework library; lower in [Framework Implementations](#framework-implementations)
### Multi-Videoconferencing
- See [Meething](https://github.com/meething/meething), a [multi-user online conference software](https://meething.space/) [implementing GUN as NAT Relay, Database, and Network](https://github.com/meething), thanks to a [coalition of work and gifts/grants](https://github.com/meething/meething/blob/master/README.md).
### Alternate Networking Socket Protocols
- [Dletta's](https://github.com/Dletta) [DHT-Proxy](https://github.com/Dletta/dht-proxy) for GUN, allowing GUN nodes and peers to find each other over DHT versus NAT-relaying through a GUN relay service. And [Johannes Valbjørn](https://github.com/sloev)'s [gun_torrent_signaling](https://github.com/sloev/gundb_torrent_signalling) signaling based on Dletta's work.
- [Oshu-Gun](#apps) is a service that implements a POP-like mail server. It and other service protocols are listed in the [Apps](#apps) section and [Plugins / Helpers](#plugins--helpers) section below.


## Apps
- [live-loc](https://github.com/isitraghav/live-loc) [demo](https://live-loc.vercel.app/)
  - A decentralized live location sharing and navigation platform ~ By [Raghav Yadav](https://github.com/isitraghav)
- [splitio](https://github.com/cryptoboid/splitio) [demo](https://splitio.vercel.app/)
  - A decentralized, p2p, e2ee, splitwise clone (bill splitting / expense-sharing webapp)
- [readthis.space](https://github.com/thrownness/readthis.space) [demo](https://readthis.space/)
  - It's a decentralized, throwaway authoring platform.
- [GUN Kanban](https://github.com/nmaro/gun-kanban/) [demo](https://gun-kanban.nmaro.now.sh/)
  - A P2P KanBan!
- [gun-poll](https://github.com/nmaro/gun-poll/) [demo](https://gun-poll.nmaro.now.sh/)
  - Polls
- [gun-calendar](https://github.com/nmaro/gun-calendar/) [demo](https://gun-calendar.nmaro.now.sh/)
  - A calendar / scheduling app
- [gun-editor](https://github.com/zilveer/gun-editor)
  - An experimental collaborative editor (partial implementation)
- [NotABug](https://github.com/notabugio/notabug)
  - A decentralized link aggregator with reddit’s classic, open source UI
- [Iris](https://github.com/irislib/iris)
  - Iris is a social networking application that stores and indexes everything on the devices of its users and connects directly with peers who run the application - no corporate gatekeepers needed.
- [LiveCodeStream](https://github.com/QVDev/codestreamer)
  - Broadcast with ease, straight from your browser
- [PushToTalk](https://github.com/QVDev/GunPushToTalk)
  - A Push to Talk demo with GUN db
- [Maskbook](https://github.com/DimensionDev/Maskbook)
  - Encrypt your posts & chats on You-Know-Where. Allow only your friends to decrypt.
- [streams](https://github.com/nmaro/streams)
  - An experimental nanoblogging engine / anonymous group chat / outliner / productivity tool
- [GiveMeCredit](https://github.com/glensimister/givemecredit)
  - A Social media application designed to give communities political independence
- [Trace](https://github.com/PsychoLlama/Trace) 
  - ~ By [PsychoLlama](https://github.com/PsychoLlama) - **[live demo](http://trace.gundb.io)**
- [Connect-4](https://github.com/PsychoLlama/connect-four) 
  - ~ By [PsychoLlama](https://github.com/PsychoLlama) - **[live demo](https://gun-c4.herokuapp.com/)**
- [TodoMVC](https://github.com/jveres/todomvc) 
  - ~ By [jveres](https://github.com/jveres) - **[live demo](http://todos.loqali.com/)**
- [GoShareData](https://github.com/zubairq/GoShareData)
  - An enterprise system for data sharing database data with colleagues 
- [JS-Trafficlights](https://github.com/niccord/js-trafficlights)
  - Trafficlights manager for limited resource access, like VPNs or remote desktops
- [SENTINL](https://github.com/sirensolutions/sentinl)
  - Clustering the Kibi/Kibana Alerting & Reporting Application _(watcher)_ ~ By [lmangani](https://github.com/lmangani) and [Sergey Bondarenko](https://github.com/sergibondarenko)
- [paStash](https://github.com/sipcapture/paStash)
  - Spaghetti I/O Event Processing, Interpolation, Correlation with Gun persistence ~ By [lmangani](https://github.com/lmangani)
- [fastify-gundb](https://github.com/lmangani/fastify-gundb)
  - Fastify is a Fast and low overhead modular web framework, supporting persistence layer using Gun ~ By [lmangani](https://github.com/lmangani)
- [PiTherm](https://github.com/paullj1/PiTherm)
  - Raspberry Pi thermostat application using Gun to sync client UIs ~ By [paullj1](https://github.com/paullj1)
- [Gewd Notes](https://gewd-notes.surge.sh/#/)
  - Workflowy clone using gun ~ By [negue](https://github.com/negue)
- [CHAIN](https://itsvetobaby.github.io/chain/)
  - Point of sale using gun w' no signup ~ By [VETO](https://github.com/itsvetobaby)
- [OVGrid - Open Virtual Grid](https://ovgrid.com/)
  - WebXR Educational Virtual World - Real-time shared experiences. ~ By [estebanrfp](https://github.com/estebanrfp)
  - Project progress videos - [@ovgrid](https://odysee.com/@ovgrid:d)
- [dKanban](https://github.com/estebanrfp/dKanban) [demo](https://dkanban.com/)
  - Distributed Real-time Kanban board that stores data in Gun. ~ By [estebanrfp](https://github.com/estebanrfp)
- [gun-voting](https://github.com/estebanrfp/gun-voting) [demo](https://gun-voting.netlify.app/)
  - Real-time distributed voting system embeddable in an iframe using Gun, Now chronological method, test it and share a voting link!. ~ By [estebanrfp](https://github.com/estebanrfp)
- [TheSource.fm](https://gitlab.com/the-resistance/thesource.fm) [demo](https://thesource.fm/)
  - The artificial intelligence that tuned the universe. ~ By [The Resistance Foundation](https://resistanceresearch.org/)
- [Ixnay](https://github.com/ixnay-main/ixnay) [demo](https://www.ixnayrepos.com/)
  - Distributed manufacture and blueprint sharing. ~ By [Antony Perillo](https://github.com/ixnay-main)
- [Agregore](https://github.com/AgregoreWeb/agregore-browser)
  - a p2p web browser that uses gundb along with other p2p protocols. ~ By [RangerMauve](https://github.com/RangerMauve)
- [Oshu-gun](https://github.com/dweorh/oshu)
  - a POP-like mail system, [supporting invitation and group chat links](https://www.oshu-gun.com/)
- [gun-overlays](https://github.com/filiphanes/gun-overlays)
  - Livestreaming Overlay along with Admin Interface, ala other broadcasting software controllers
- [CIFNEW](https://github.com/SystemdSailor/CIFNEW)
  - Decentralized Career Information For NewFish, a decentralized career information sharing application.
- [Shogun Linda](https://github.com/scobru/shogun-linda) [website](https://linda.shogun-eco.xyz/)
  - A decentralized chat protocol based on Signal protocol encrypted messages and GunDB for storage. ~ By [scobru](https://github.com/scobru)
- [Shogun Wormhole](https://github.com/scobru/shogun-wormhole) [website](https://wormhole.shogun-eco.xyz/)
  - Secure P2P file transfer tool built with IPFS and GunDB. End-to-end encrypted file sharing with human-readable codes. ~ By [scobru](https://github.com/scobru)
- [Shogun Auth](https://github.com/scobru/shogun-auth) [website](https://auth.shogun-eco.xyz/)
  - Decentralized authentication system built on GunDB. Secure, private, and user-controlled identity management. ~ By [scobru](https://github.com/scobru)
- [Shogun Stealth](https://github.com/scobru/shogun-stealth) [website](https://shogun-stealth.vercel.app/)
  - Privacy-focused address system for the powered by gundb. Anonymous transactions and identity protection. ~ By [scobru](https://github.com/scobru)
- [Shogun Space](https://github.com/scobru/shogun-space) [website](https://shogun-space.vercel.app/)
  - Decentralized social space. Customize your profile and connect with others in a peer-to-peer network. ~ By [scobru](https://github.com/scobru)
- [Shogun Scan](https://github.com/scobru/shogun-scan) [website](https://scan.shogun-eco.xyz/)
  - GunDB Network Monitor. Real-time visualization of network health and mesh connectivity. ~ By [scobru](https://github.com/scobru)
- [Shogun Tunecamp](https://github.com/scobru/shogun-tunecamp) [website](https://tunecamp.vercel.app/) [example instance](https://sudorecords.scobrudot.dev/)
  - A decentralized music streaming platform for independent artists and labels. ~ By [scobru](https://github.com/scobru)


## Plugins / Helpers

- [gun-avatar](https://gun-avatar.js.org)
  - SEA public key visualizer - great for gun user avatars and room backgrounds
- [GunStreamer](https://github.com/QVDev/GunStreamer)
  - Streaming component for Gun db.
- [gun-inspector](https://github.com/anoxxy/gun-inspector)
  - Gun Node visualizer and editor
- [visualGraph](https://github.com/dletta/visualGraph)
  - Gun Utility to Traverse Graph and use d3.js to visualize
- [gun-graphin](https://github.com/lmangani/gun-graphin)
  - Gun Graph visualization and Navigation using [Graphin](https://github.com/antvis/Graphin) library
- [Gun-scape](https://github.com/lmangani/gun-scape)
  - GunDB Cytoscape Graph Visualizer + Live Editor
- [CRDT Continuous Sequence](https://github.com/nmaro/crdt-continuous-sequence)
  - Makes CRDT sets orderable
- [gunjs trust share key](https://github.com/Lightnet/gunjstrustsharekey)
  - gun.js Trust and Share Key functions simple.
- [polyGun](https://github.com/lmangani/polyGun-letsencrypt)
  - GunDB Polyglot Server [ https/wss + letsencrypt ]
- [gun-host](https://github.com/qxip/gun-host)
  - GunDB HTTP/HTTPS Server and API  ~ By [Sergey Bondarenko](https://github.com/sergibondarenko)
- [gun-kibana-graph](https://github.com/lmangani/kibana_graph)
  - Visualization Plugin to display Gun graphs in Kibana ~ By [lmangani](https://github.com/lmangani)
- [gun-synclist](https://www.npmjs.com/package/gun-synclist) Get an Array with full nodes on init, after that only the changed - full - node, its soul and its index. ~ By [Stefdv](https://github.com/stefdv)
 - [gun-tag](https://www.npmjs.com/package/gun-tag)
Tag, untag, filter and find intersects on nodes  ~ By [Stefdv](https://github.com/stefdv)
- [gun-schema](https://github.com/gundb/gun-schema)
  - Schema validation module for node and the browser ~ By [RangerMauve](https://github.com/RangerMauve)
- [labelmaker](https://github.com/PsychoLlama/labelmaker)
  - Organize and index data into groups with tags ~ By [PsychoLlama](https://github.com/PsychoLlama)
- [onward](https://github.com/gundb/onward)
  - Listen for changes on an entire document at once ~ By [amark](https://github.com/amark)
- [reticle](https://github.com/PsychoLlama/Reticle)
  - Namespace your data, preventing naming conflicts and adding clear separation between apps ~ By [PsychoLlama](https://github.com/PsychoLlama)
- [synchronous](https://github.com/gundb/synchronous)
  - One way deep (document oriented) object data binding, similar to [onward](https://github.com/gundb/onward) ~ By [amark](https://github.com/amark)
- [gun-ws](https://npmjs.org/package/gun-ws) [on Github](https://github.com/d3x0r/gun-ws)
  - Extended websocket provider for Gun.  Initially meant to provide a way to connect multiple servers to a single 
  - Gun instance ~ By [d3x0r](https://github.com/d3x0r)
    - Uses 'ws' npm package for websockets.  Should either migrate to [sack.vfs](https://www.npmjs.com/package/sack.vfs#websocket-module)
- [load](https://github.com/IMGNRY/load)
  - Load full document structures to Gun ~ By [IMGNRY](https://github.com/IMGNRY)
- [gun-most](https://github.com/ctrlplusb/gun-most)
  - Extends gunDB with the ability to chain into most.js observables ~ By [ctrlplusb](https://github.com/ctrlplusb)
- [graphql-gun](https://github.com/brysgo/graphql-gun)
  - Augmented graphql query interface for Gun
- [bullet](https://github.com/bugs181/bullet)
  - Alternative syntax to Gun, promise support, utility modules, and easy Gun adapter events.
- [gun-appendOnly](https://github.com/GoodDollar/gun-appendOnly)
  - Support append only node keys on a first-come-first-served basis and allow modification to key content based on SEA users
- [gun-hue](https://github.com/PsychoLlama/gun-hue)
  - Explore and change your hue lighting with gun! ~ By [PsychoLlama](https://github.com/PsychoLlama)
- [gun-ui-lcd](https://github.com/Stefdv/gun-ui-lcd) 
  - Component to attach an html lcd to Gun ~ By [Stefdv](https://github.com/Stefdv)
- [gun-util](https://github.com/diatche/gun-util)
  - Convenience and utility methods for Gun, including:
    1. [DateTree](https://github.com/diatche/gun-util#DateTree): A time graph for efficient storage, iteration and lookup of time based data.
    2. [Encryption](https://github.com/diatche/gun-util#Encryption): Easy bulk encryption.
    3. [GunUser](https://github.com/diatche/gun-util#GunUser): Promises and safety checks for authentication.
- [griffin](https://github.com/GiraffeKey/griffin)
  - A decentralized document-oriented database. Built with Gun and implements an API and query language similar to MongoDB.
- [Lone Wolf Protocol](https://github.com/connor-davis/lonewolf-protocol)
  - A decentralized messaging protocol built with Gun.
- [gun-fetch](https://github.com/resession/gun-fetch)
  - Use Gun with fetch and a uri scheme. ~ By [resession](https://github.com/resession)
- [Gunsafe (alpha API & CLI)](https://github.com/draeder/gunsafe), NPM: [Gunsafe](https://www.npmjs.com/package/gunsafe)
  - A decentralized secure vault API and CLI built on Gun chain, secured by SEA, with gunsafe vault synchronization across devices ~ By [Daniel Raeder](https://github.com/draeder)
- [Shogun Core](https://github.com/scobru/shogun-core)
  - A comprehensive SDK for building decentralized applications that simplifies authentication, wallet management, and decentralized data storage. ~ By [scobru](https://github.com/scobru)


## Framework Integrations
- [@gun-vue](https://gun-vue.js.org)
  - A collection of Vue 3 composable functions, pluggable components and tech demos of using Gun with Vue reactivity system. 
- [Gun Phaser Multiplayer Boilerplate](https://github.com/mimiza/webpack-gun-phaser-multiplayer-boilerplate)
  - A boilerplate for starting a multiplayer web game project with Phaser + Gun by [mimiza](https://github.com/mimiza)
- [Google Cloud Function](https://github.com/mimiza/google-cloud-function-gun)
  - An example of using Google Cloud Function + Gun by [mimiza](https://github.com/mimiza)
- [svelte gundb example](https://github.com/ak5/svelte-gun-example)
  - This is a project template for Svelte apps with the gun database.
- [Remix.GUN - React v18](https://github.com/bresnow/remix.gun-react-18-streaming)
  - Project template for deploying [Remix](https://remix.run) http server/GUN relay server. Shipped with loader/ action context api.
- [sapper/svelte gundb example](https://gitlab.com/trokster/svelte-sapper-gun-template)
  - This is a project template for Sapper/Svelte apps with the gun database. The server is served alongside the page and accessing at location.origin + "/gun". Sapper is a framework designed with svelte to facilitate offline first functionality and all svelte goodness.
- [Weir](https://github.com/rm-rf-etc/weir)
  - Auto-generate react component data bindings to gundb nodes
- [vue-gun](https://github.com/sjones6/vue-gun)
  - Vue plugin to add Gun integration ~ By [sjones6](https://github.com/sjones6)
- [gun-react-native](https://github.com/sjones6/gun-react-native)
  - A distribution of Gun designed to work with React Native out of the box ~ By [sjones6](https://github.com/sjones6)
- [as](https://github.com/amark/gun/wiki/as)
  - Mark's personal UI Framework with deep assumptions and opinionated bindings to GUN ~ By [amark](https://github.com/amark)
- [gun-realm](https://github.com/sjones6/gun-realm)
  - A React Native RealmJS adapter for GunJS ~ By [sjones6](https://github.com/sjones6)
- [gun-ui-gauge](https://github.com/Stefdv/gun-ui-gauge)
  - (Still under development to fit the latest Gun version ( 0.9.x ) )
  - Add a GunDB controlled gauge to your webpage ~ By [Stefdv](https://github.com/Stefdv)
- [Node-RED](https://github.com/TotallyInformation/node-red-contrib-gun-db) ~ By [TotallyInformation](https://github.com/TotallyInformation)
- [purescript-bf-gun](https://github.com/yornaath/purescript-bf-gun)
  - gundb bindings for purescript ~ by [Yornaath](https://github.com/yornaath)
- [Shogun Starter](https://github.com/scobru/shogun-starter)
  - TypeScript/React starter template with decentralized authentication and GunDB integration. ~ By [scobru](https://github.com/scobru)

## Alternative Implementations

- Typescript: [ChainGun](https://github.com/chain-gun)
- Java: [JGUN](https://github.com/ChronosX88/JGUN), [Gun.Java](https://github.com/anubiann00b/Gun.Java) (not implemented fully)  
- Python: [PyGUNDB](https://github.com/xmonader/pygundb)  
- Golang: [GUNDB Port Go](https://github.com/miguelmota/gundb-port-go), [Esgopeta](https://github.com/cretz/esgopeta)
 
## Storage Adapters

 - [gun-level](https://github.com/gundb/gun-level)
A LevelDB adapter that works with the levelDB module ecosystem ~ By [PsychoLlama](https://github.com/PsychoLlama)

 - [gun-level-browser-indexedDB](https://github.com/zrrrzzt/choo-gun-leveldb-test)
Example of LevelDB binding with indexedDB in the browser with GUN and choo ~ By [zrrrzzt](https://github.com/zrrrzzt)

 - [gun-mongo](https://github.com/sjones6/gun-mongo)
A MongoDB Adapter that stores entire nodes in Mongo documents ~ By [sjones6](https://github.com/sjones6)

 - [gun-mongo-key](https://github.com/sjones6/gun-mongo-key)
A MongoDB Adapter that stores nodes as key:value pairs in Mongo documents ~ By [sjones6](https://github.com/sjones6)

 - [gun-db](https://npmjs.org/package/gun-db)[(on Github)](https://github.com/d3x0r/gun-db)
Sqlite/ODBC storage adapter for Gun ~ By [d3x0r](https://github.com/d3x0r)
    - Depends on [sack.vfs](https://npmjs.org/package/sack.vfs#sqlite-interface).  Can provide encryption for storage.

 - [gun-file](https://npmjs.org/package/gun-file)[(on Github)](https://github.com/d3x0r/gun-db)
Local Storage adapter for Gun ~ By [d3x0r](https://github.com/d3x0r)
    - Depends on [JSON6](https://npmjs.org/package/json-6)

 - [gun-cassandra](https://github.com/lmangani/gun-cassandra)
Experimental Cassandra / Elassandra persistence layer for Gun ~ By [lmangani](https://github.com/lmangani)

 - [gun-elastic](https://github.com/lmangani/gun-elastic)
Experimental Elasticsearch persistence layer for Gun/Flint ~ By [lmangani](https://github.com/lmangani)

 - [gun-flint](https://github.com/sjones6/gun-flint)
Micro-framework for building Gun adapters ~ By [sjones6](https://github.com/sjones6)

 - [gun-adapter-perf](https://github.com/sjones6/gun-adapter-perf)
https://github.com/sjones6/gun-adapter-perf ~ By [sjones6](https://github.com/sjones6)

 - [gun-azure](https://github.com/amark/gun/pull/1366) Microsoft Azure GUN Storage Plugin ~ By [ironic833](https://github.com/ironic833)

 

## Examples

Examples, demos and tools demonstrating Gun features and capabilities

 - [GitHub Examples](https://github.com/amark/gun/tree/master/examples)
Original, up to date Gun examples

 - [gun-scape](https://github.com/lmangani/gun-scape)
GunDB Cytoscape Graph Visualizer with [Live Editor](https://goo.gl/qDTBx7)

 - [Next.js](https://github.com/zrrrzzt/gun-next-example)
Example of how to get started with Next.js and GUN!

 - [GunStore.io](https://github.com/lmangani/gunstore.io) 
Storing data in Gun DB by sending simple HTTP requests & custom URLs

- [postMessage](https://github.com/MayGame/maygame.github.io/blob/mistress/gun_kata.html)
postMessage API integration for iframes. [inner](https://github.com/MayGame/maygame.github.io/blob/mistress/frames/kata_inner.html)

- [Gun Voice Recording](https://gist.github.com/connor-davis/21bca918ac09488e5599f1446d4caefc)
Simple audio recording using MediaRecorder with Gun.

- [Gun custom index](https://github.com/rococtz/gun_examples/tree/master/index_by_gender)
An example of how you can index a list of items based on object property (in this case, index a list of people by gender and retrieve only the people
of a certain gender in an efficient way)

- [User catalogue](https://github.com/rococtz/gun_examples/tree/master/users_catalogue) An example of how you can list all the users in your app based on registering users against a content addressed catalogue

## React

- [gundb-react-todolist](https://github.com/treinberger/gundb-react-todolist)
Simple todo-list using gun and react-gun

- [react minimalist example with hooks](https://codesandbox.io/s/react-playground-forked-dceh9)
Minimalist example on how use gun with basic React hooks such as `useState` and `useEffect` and functional components:
    * subscribe to stream after mounting with `useEffect` hook
    * unsubscribe from stream when unmounting component
    * create an item in a node
    * list all items from that node
    * delete item from node

- [react text search by indexed text](https://codesandbox.io/s/react-playground-forked-631nt)
Example on how to save a list of items in Gun, index them by name (or whatever prop you need) and perform a very efficient search.

- [gunDB + React + Express user auth](https://github.com/SuaYoo/gundb-react-express-auth-example) example with:
    * sign up/sign in/change password
    * update user's "public" profile
    * multi-tab session syncing
    * access control using JWT access tokens and SEA certificates

- [Shogun Button React](https://github.com/scobru/shogun-button-react)
This library provides a simple yet powerful way to add multi-method authentication, account management, and real-time data synchronization to your React applications. ~ By [scobru](https://github.com/scobru)

## Snippets
[Snippets page](https://github.com/amark/gun/wiki/Snippets) with various examples of Gun patterns/features.

## Deployment

 - [arsenal-dock](https://github.com/sjones6/arsenal-dock)
A Docker container for running GunJS
 - [Shogun Relay](https://github.com/scobru/shogun-relay)
Relay server with UI dashboard, facilitating communication between decentralized nodes using GunDB and IPFS. ~ By [scobru](https://github.com/scobru)

## Defunct

Items that have succumbed to link rot.

- Items with archived links
  - _Add any links to Internet Archive / Wayback machine or other sources here!_
- These items unfortunately have no known archived links
  - [creeper.im](https://creeper.im)
    - Send public messages to nearby people.

## Archive

The old pages are: (these will be archived after migrated to this page)

 - [Projects](https://github.com/amark/gun/wiki/Projects)
 - [Modules](https://github.com/amark/gun/wiki/Modules)
 - [Snippets (v0.6.x)](https://github.com/amark/gun/wiki/Snippets-(v0.6.x))
 - [Snippets (v0.3.x)](https://github.com/amark/gun/wiki/Snippets-(v0.3.x))