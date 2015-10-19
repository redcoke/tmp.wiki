AWS アーキサンプル


### DynamoDB
- テーブルの作成（CreateTable）
- Primary Key
    - Table Name : **hogeDB**
    - Primary Key Type : **Hash**
    - Hash Attribute Name : **Id**
- Add indexes(Optional)
    - スキップ
- Provisioned Throughput Capacity
    - Read Throughput: 1
    - Wright Throughput: 1
- Throughput Alarms (Optional)
    - チェックボックスをOFFにしてスキップ
- Summary(Review)
    - create



### APIGateway - Lambda

- blueprint で microservice-http-endpoint を選択
- Configure function で下記を設定
    - Name : ** hogeFunction **
    - Runtime : Node.js
- Lambda function code で以下を設定

```
console.log('Loading function');

var doc = require('dynamodb-doc');
var dynamo = new doc.DynamoDB();

exports.handler = function(event, context) {
    var scanParams = {
      "TableName": "hogeDB",
      "Select": "ALL_ATTRIBUTES"
    };
    dynamo.scan(scanParams, context.done);
};
```

- Lambda function handler and role で下記を設定
    - Handler : index.handler
    - Role : lambda dynamo

- Advanced settings で下記を設定
    - Memory (MB) : ** 128 **
    - Timeout : 0 min 1 sec

- Next を押す

- Configure endpoints で下記を設定
    - API endpoint type : API Gateway
    - API name : ** hogeService **
    - Resource name : /hogeFunction
    - Method : ** GET**
    - Deployment stage : prod
    - Security : ** Open **

- Next を押す
- Create Function を押す

### APIGateway - Lambda動作確認
DynamoDBにデータを突っ込む
```
 { "id": 2, "value": "fuga" }, { "value": "hoge", "id": 1 }
```

※自分は突っ込む方法として、Lambda関数を一時的に下記に書き換えて ** Save and Test ** で実行した

```javascript
console.log('Loading function');

var doc = require('dynamodb-doc');
var dynamo = new doc.DynamoDB();

exports.handler = function(event, context) {
    var params = {
        TableName: "hogeDB",
        Item: {id: 1, value: "hoge"}
    };
    dynamo.putItem(params, context.done)
};
```

- API EndPointURL に表示 されたURL をブラウザからアクセスし、下記が表示されるのを確認
```
 {"id":"1","value":"hoge"} 
```

### API Gateway CORS 対応

フツーに上記のままだと、 ** Access-Control-Allow-Origin ** でHTMLから呼び出せない。

- APIGatewayコンソールで ** /hogeFunction Methods ** を選択
- CreateMethod で OPTIONS を追加
- Options Setup にて下記を設定し Save
    - integration type : Lambda function
    - Lambda Region : us-west-2
    - Lambda Function : hogeFunction
- OPTIONS - Method Execution から ** Method Response ** をクリック
- hogeFunction - OPTIONS - Method Response 画面で、200 を選択し、** Add Header ** で 下記を追加
    - Access-Control-Allow-Headers
    - Access-Control-Allow-Methods
    - Access-Control-Allow-Origin
- OPTIONS - Method Execution から ** Integration Response ** をクリック
- Header Mappings に下記を設定
    - Access-Control-Allow-Headers :
        - 'Content-Type,X-Amz-Date,Authorization,X-Requested-With,X-Requested-By'
    - Access-Control-Allow-Methods
        - 'GET,POST'
    - Access-Control-Allow-Origin
        - '*'
- /hogeFunction - GET - ** Method Response ** にて、200に下記を設定
    - Access-Control-Allow-Origin
- /hogeFunction - GET - ** Integration Response **  にて、200 に下記を設定
    - Access-Control-Allow-Origin
        - '*'
- /hogeFunction を デプロイする

- link
    - API Gateway でメソッドの CORS を有効にする  
http://docs.aws.amazon.com/ja_jp/apigateway/latest/developerguide/how-to-cors.html
    - Amazon API Gateway をクロスオリジンで呼び出す (CORS)   
http://dev.classmethod.jp/cloud/aws/amazon-api-gateway-cors/

### S3

- 適当にバケットを作成
- hogeUI というフォルダを作成する
- hogeUIフォルダ中に下記ファイルアップロードする
    - index.html（中身は下記参照）
    - jquery-1.9.1.min.js
- アップロードしたファイルのアクセス許可をEveryOne 読み込みOKにする


index.html
```html
<html>
<head>
<meta charset="UTF-8" />
<script src="jquery-1.9.1.min.js"></script>
<script>
$( function() {
    $.getJSON("https://xxxxxx.execute-api.us-west-2.amazonaws.com/prod/hogeFunction", function(data) {
        items = data.Items;
        items.sort(function(v1,v2){
            return (v1.id > v2.id ? 1 : -1) ;
        });
        for(var i in items){
            $("#hoge").append("<tr><td>" + items[i].id + "</td><td>" + items[i].value + "</td></tr>");
        }
    });
});
</script>
</head>
<body>
<table border="1" id="hoge">
<tr><th>ID</th><th>VALUE</th></tr>
</table>
</body>
</html>

```

xxxxxxxxxxx の部分は、APIGatewayのEndPointURL に置き換えて。

### 動作確認

S3にUPした ** index.html ** にブラウザからアクセス

| id | value |
| --- | --- |
| 1 | hoge |
| 2 | fuga |

のように表示されればOKです。

### スケジュール実行（Lambda）
- Create a Lamdba function
- bluePrint はskip
- コードは以下

```javascript
console.log('Loading function');

var doc = require('dynamodb-doc');
var dynamo = new doc.DynamoDB();

exports.handler = function(event, context) {
    var max = 0;
    var scanParams = {
      "TableName": "hogeDB",
      "Select": "ALL_ATTRIBUTES"
    };

    dynamo.scan(scanParams, function(err, res) {
        if (res !== null && res.Items !== null) {
            var items = res.Items;
            for(var i in items) {
                if (items[i].id > max) {
                    max = items[i].id;
                }   
            }
        }
        var params = {
            TableName: "hogeDB",
            Item: {id: max + 1, value: "hoge" + (max + 1)}
         };
        dynamo.putItem(params, context.done);
    });
};
```

- create

- EventSource
- Add Event Source
    - Event source type : **Scheduled Event** を選択
    - Name : fugaSchedule
    - Schedule expression : rate(1 hour)
- submit

- link
    - LambdaのScheduleイベントでEC2を自動起動＆自動停止してみた  
http://dev.classmethod.jp/cloud/aws/lambda-scheduled-event-updown/