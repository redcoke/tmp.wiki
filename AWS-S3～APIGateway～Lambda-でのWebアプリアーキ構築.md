AWS アーキサンプル

### Lambda

- blueprint で microservice-http-endpoint を選択
- Configure function で下記を設定
    - Name : ** hogeFunction **
    - Runtime : Node.js
- Lambda function code で以下を設定

```
exports.handler = function(event, context) {
    context.succeed({"id":"01","date":"2015/01/01/00:00:00"});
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

- API EndPointURL に表示 されたURL をブラウザからアクセスし、下記が表示されるのを確認
```
 {"id":"01","date":"2015/01/01/00:00:00"} 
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
- index.html にブラウザからアクセス

index.html
```html
<html lang="ja">
<head>
<meta charset="UTF-8" />
<script src="jquery-1.9.1.min.js"></script>
<script>
$( function() {
    $.getJSON("https://*******.amazonaws.com/prod/hogeFunction", function(data){
        for(var i in data){
            $("#hoge").append("<tr><td>" + data[i].id + "</td><td>" + data[i].date + "</td></tr>");
        }
    });
});
</script>
</head>
<body>
<table border="1" id="hoge">
<tr><th>ID</th><th>DATE</th></tr>
</table>
</body>
</html>
```
