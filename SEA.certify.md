_**THIS IS AN EARLY EXPERIMENTAL COMMUNITY SUPPORTED METHOD THAT MAY CHANGE API BEHAVIOR WITHOUT WARNING IN ANY FUTURE VERSION.**_

Do you want to allow someone to write to parts of your graph using their own key pair? Yes, this feature is for you. With SEA.certify, you can **create a Certificate and give it to the people that you allow to write to your own graph**. A Certificate is a plain text that describes **WHO** have the right to write to your graph, and **WHERE** they can write, and until **WHEN**. You don't need to encrypt the Certificate, because it must be in plain text and interpretable by everyone and every peer/machine so that everyone/every peer/every machine could sync the incoming writes (using _**gun.put(data, null, {opt: {cert: certificate}})**_).

When you issue a Certificate, your pub won't be shown in the Certificate. No one knows who created a Certificate. When the Certificate is used in a gun.put function, it will be verified by SEA against the pub of the graph owner.

# HOW TO USE SEA.CERTIFY

```javascript
SEA.certify(certificants, policies, authority, cb, opt)
```

* **certificants**: Certificants of the Certificate. These are the people you allow to write to your own graph. This could be:
  * Everyone _**[string]**_: '*' <-- Star symbol means everyone/wildcard.
  * A group of people _**[Array]**_: [Bob.pub, Dave.pub, Lili] <-- _Lili_ is an Object that contains _pub_ as a key, and SEA.certify will look for _Lili.pub_.
  * A person _**[String || Object]**_: Pub of a person (ie. Bob.pub), or an Object that contains _pub_ as a key (ie. just Bob).

* **policies** _**[LEX String || Array of LEXs || LEX Object]**_: The rules of the Certificate. A string ('inbox'), or a LEX object {'*': 'inbox'}, or an Array of [LEX objects || strings]. These rules are used to check against Path and Key using Gun.text.match or String.match. These rules are used to check against **path**.
  
  **Path is the string that stands after the graph owner's Pub** when someone tries to put data to your graph. For example, Bob is trying to run a gun.put like this: 

```
gun.get('~'+YourPub).get('private').get('deep').get('deeper').put('secret')
``` 

In this case, the Path is ```private/deep``` and Key is ```deeper``` and Value is ```secret```.
  * **policies.read** _**[LEX String || Array of LEXs || LEX Object]**_: Rules for **read** permissions, TO BE DEVELOPED.
  * **policies.write** _**[LEX String || Array of LEXs || LEX Object]**_: Rules for **write** permissions. You can set **write** rules directly in **policies** if there is no **policies.read**. In case you have **policies.read**, you need to set **policies.write**.
  
  **OVERWRITE-PROOF**: If any LEX object is matched, and that LEX object has Key "+" and its Value contains "*", like this ```{"*": "something", "+": "*"}``` , then **either Path string or Key string must contain Certificant's Pub string**. Certificant's Pub is the pub key of the one who puts. This feature helps fight against data overwrite, but it is flexible because multiple users can still update the same Path, and everyone can still have their own space if required.

  **KEEP IN MIND:** The above OVERWRITE-PROOF feature is not part of RAD/LEX feature, although it is injected to a LEX object. RAD/LEX only have 4 operators: ```=, *, >, <```
  
  To learn more about RAD/LEX, please check out these docs: https://gun.eco/docs/RAD or https://gun.eco/docs/LEX
  
  **Some examples of policies:**

```javascript

{"*": "notifications", "+": "*"} // Path must start with "notifications", then Path or Key must contain Certificant's Pub (it's just (path||key).indexOf(pub))

{"#": {"*": "inbox"}} // Path must start with "inbox". "get('inbox').get('Alice').get('secret').put('abc', null, cert)" and "get('inbox').get('Bob').get('sensitive').put('something', null, cert)" ARE ALL OK.

{"#": {"*": "project"}, ".": {"*": "Bob"}, {"+": "*"}} // Path must start with "project" and Key must start with "Bob", then Path or Key must contain Certificant's Pub.

"inbox/Bob" // Path must equal "inbox/Bob", it is a LEX exact match {"=":"inbox/Bob"}

["inbox", {"*":"projects", "+": "*"}, {"*":"employees"}] // an Array of rules. If any matches, continue.
```

* **authority**: Certificate Authority or Certificate Issuer. This is your priv, or your key pair.

* **cb**: A callback function that runs after a Certificate is created.

* **opt**: Options of the Certificate. _Opt_ is an object that describe WHEN the Certificate expires, and a BLACKLIST in case you want to revoke access that you gave to someone.
  * **opt.expiry** **[Integer || Float]**: A timestamp (ie. _Date.now()+10000_ or _Gun.state()+10000_) to set the Certificate to expires in the future.
    * If **opt.expiry** IS NOT SET, the Certificate is valid PERMANENTLY, and this is dangerous!
  * **opt.blacklist** **[String || Object]**: A blacklist, in case you want to revoke _ie. Bob_ after giving him the Certificate.
    * **opt.blacklist.read [String || Object]**: path or a Gun ref object ```{'#': '~ManagerPub/blacklist'}``` to the READ blacklist.
    * **opt.blacklist OR opt.blacklist.write [String || Object]**: path or a Gun ref object ```{'#': '~ManagerPub/blacklist'}``` to the WRITE blacklist.

    * If it is a string and starts WITH '~', _ie. '~AlicePub/blacklist'_, SEA will look for it at

```
gun.get('~AlicePub/blacklist').get(Bob.pub).once(value => value === true || value === 1)
```

    * If it starts WITHOUT '~', _ie. 'blacklist'_, SEA will look for it at 

```
gun.get('~YourPub').get('blacklist').get(Bob.pub).once(value => value === true || value === 1)
```

    * If SEA finds the **value** and it equals **true** or **1**, then Bob is blacklisted and SEA won't sync his writes.

# SOME EXAMPLES

```javascript
var Alice = await SEA.pair()
var AliceHusband = await SEA.pair()
var Bob = await SEA.pair()
var Dave = await SEA.pair()

// Alice wants to allow Bob and Dave to use write to her "inbox" and "stories" UNTIL TOMORROW
// On Alice's side:
var certificate = await SEA.certify([Bob.pub, Dave.pub], [{"*": "inbox", "+": "*"}, {"*": "stories"}], Alice, null, {expiry: Gun.state()+(60*60*24*1000), blacklist: 'blacklist'})

// Now on Bob/Dave's side, they can write to Alice's graph using gun.put:
gun.get('~'+Alice.pub).get('inbox').get('deeper').put('hello world', null, {opt: {cert: certificate}}) // {opt: {cert: certificate}} is how you use Certificate in gun.put

// Now Alice wants to revoke access of Bob. She has TWO OPTIONS. OPTION 1 is to manage the blacklist by herself.
user.get('blacklist').get(Bob.pub).put(true) // OPTION 1: She directly manages her blacklist, in her graph.

// OPTION 2: Alice could point the blacklist to her husband's graph:
user.get('blacklist').put({'#': '~'+AliceHusband.pub+'/blacklist'})

// Now on AliceHusband's side, HE can add Bob to his blacklist:
user.get('blacklist').get(Bob.pub).put(true)
```