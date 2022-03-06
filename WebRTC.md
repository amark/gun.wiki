Here is the W3C standards compliant way to gather statistics from a WebRTC connection. This should work in all modern browsers.

```js
// The async function allows using "await". You can also do pc.getStats().then(callback) in a non-async context.
(async () => {
  const report = await pc.getStats();
  for (let dictionary of report.values()) {
    console.log(dictionary.type);
    console.log('  id: ' + dictionary.id);
    console.log('  timestamp: ' + dictionary.timestamp);
    Object.keys(dictionary).forEach(key => {
      if (key != 'type' && key != 'id' && key != 'timestamp')
        console.log('  ' + key + ': ' + dictionary[key]);
    });
  }
})();
```

The list of statistics that will be returned can be found [here](https://docs.google.com/document/d/1z-D4SngG36WPiMuRvWeTMN7mWQXrf1XKZwVl3Nf1BIE/edit#).