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