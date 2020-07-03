So you want to build a decentralized Twitter with cryptographic verification and that works right in the browser, with normal user logins that work from any device? All with MIT licensed Open Source code? 

Then you've come to the right spot! First, watch these 1 minute cartoon explainer videos on how cryptography works:

<a href="./Cartoon-Cryptography"><img src="http://img.youtube.com/vi/ccKThyaDR30/0.jpg" width="100%"></a>

Second, thanks to the work of [@mhelander](https://github.com/mhelander) on SEA (Security, Encryption, Authorization), your app will use the latest native Web Crypto API for all the functions explained in the video series, like ECDSA, PBKDF2, AES, and more. Here is a demo of it working in action:

<div style="position: relative; padding-bottom: 56.25%;"><iframe src="https://www.youtube.com/embed/52Z72bDCtMU" frameborder="0" allowfullscreen style="border: 0px; position: absolute; width: 100%; height: 100%;"></iframe></div>

To get started building your app, just include SEA in your app:

```html
<script src="https://cdn.jsdelivr.net/npm/gun/gun.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gun/sea.js"></script>
```

> Note: If the CDN becomes compromised, your app could be hacked, consider Electron-ifying your app to remove any hosts.

Now in your javascript you can instantiate gun and and reference your user:

```javascript
var gun = Gun();
var user = gun.user();
```

To create a cryptographic identity backed by a public/private key-pair (see the video explainer), just do:

```javascript
// Browser Native Web Crypto API is used to PBKDF2 extend your password.
user.create('alice', 'unsafepassword', function(ack){
  // done creating user!
});
```

Once you have created a user, you can log into it from any other device because the keypairs are encrypted with the PBKDF2 proof of work (to prevent hackers from brute forcing your account) and synced to your other devices for you to locally login with your normal username and password combo:

```javascript
// Browser Native Web Crypto API is used to PBKDF2 extend your password.
user.auth('alice', 'unsafepassword', function(ack){
  // logged in!
});
```

Your account credentials are automatically encrypted end-to-end so nobody else except for you can access it.

Finally, you can then save data to their account that nobody else can write to, but that we want to be publicly readable:

```javascript
var alice = {name: "Alice"};
alice.boss = {name: "Fluffy", species: "Kitty", peon: alice};
user.get('profile').put(alice);
```

When it is stored on disk or sent over the wire, it uses cryptographic signatures (see the video explainer), to secure the account and data without relying upon any trusted servers!

And then when you use GUN to read the data, it automatically verifies the data for you:

```javascript
user.get('profile').get('boss').get('peon').get('name').once(function(data){
  console.log("The boss's peon's name is:", data); // Alice
});
```

Try running it yourself at https://codepen.io/anon/pen/QajxOz?editors=1012 !

Now that you have P2P identities, we will combine it to create a list of tweets from the user - [follow along the 5 minute interactive P2P tutorial](https://gun.eco/docs/Todo-Dapp)!

Now you have built a fully decentralized app with GUN, congratulations! Check out the rest of the docs to learn more, like how to synchronize your data with other peers or about the rest of the API.

For instance, you can also create shared, end-to-end encrypted private messages and profiles like LinkedIn and others:

<div style="position: relative; padding-bottom: 56.25%;"><iframe src="https://www.youtube.com/embed/ZiELAFqNSLQ" frameborder="0" allowfullscreen style="border: 0px; position: absolute; width: 100%; height: 100%;"></iframe></div>

Cheers,

The GUN Team