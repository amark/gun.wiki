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