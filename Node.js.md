## install node.js

    $ yum -y install epel-release
    $ npm -v
    $ yum -y install nodejs npm --enablerepo=epel
    $ node -v

## coding & access

vi helloworld.js
```javascript
var http = require('http');
http.createServer(function (req, res) {
  res.writeHead(200, {'Content-Type': 'text/plain'});
  res.end('Hello World\n');
}).listen(8080);
console.log('Server running at http://localhost:8080/');
```

```
node helloworld.js
```

