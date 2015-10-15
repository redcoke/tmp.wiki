creating oct.15
----

### API Gateway -> Lambda

* Blueprint : microservice-http-endpoint 
* Runtime: Node.js
* Security: Open

sample code

```javascript
console.log('Loading function');

var doc = require('dynamodb-doc');
var dynamo = new doc.DynamoDB();

exports.handler = function(event, context) {
    //console.log('Received event:', JSON.stringify(event, null, 2));

    var operation = event.operation;
    delete event.operation;

    switch (operation) {
        case 'create':
            dynamo.putItem(event, context.done);
            break;
        case 'read':
            dynamo.getItem(event, context.done);
            break;
        case 'update':
            dynamo.updateItem(event, context.done);
            break;
        case 'delete':
            dynamo.deleteItem(event, context.done);
            break;
        case 'list':
            dynamo.scan(event, context.done);
            break;
        case 'echo':
            context.succeed(event);
            break;
        case 'ping':
            context.succeed('pong');
            break;
        default:
            context.fail(new Error('Unrecognized operation "' + operation + '"'));
    }
};
```

sample event

```json
{ 
   "operation": "echo", 
   "somekey1": "somevalue1", 
   "somekey2": "somevalue2" 
}
```

result

```json
{
    "somekey1": "somevalue1",
    "somekey2": "somevalue2"
}
```

Security を 'AWS IAM' や 'Open with access key' にすると
ブラウザからのリクエストに関してはエラーがでてしまう。

```json
{
    "message": "Missing Authentication Token"
}
```

### S3 -> Lambda
