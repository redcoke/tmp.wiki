
### JQuery サンプル

```
<html>
<head>
<script type="text/javascript" src="jquery-1.9.1.min.js"></script>
<script type="text/javascript">
$( function() {
    $("input:button").click(function(){
        alert('hoge');
    });
    $("#fuga").click(function(){
        alert('fuga');
    });
});
</script>
</head>
<body>
    <input type="button" value="hoge" id="hoge" />
    <input type="button" value="fuga" id="fuga" />
</body>
</html>
```

### JQuery 埋め込み

    <script type="text/javascript" src="jquery-1.9.1.min.js"></script>

### JQuery 文法

pure js の場合
```javascript
document.getElementById("test").innerHTML = "hello world!";
```

jquery の場合
```javascript
$("#test").text("hello world!");
```
- link
    - http://www.jquerystudy.info/tutorial/

### JQueryのお約束

```javascript
jQuery(document).ready(
  処理
);
```

または下記でも同じ

```javascript
$(
  処理
);
```


### JSON文字列を扱うサンプル

```
<html>
<head>
<meta charset="UTF-8" />
<script src="jquery-1.9.1.min.js"></script>
<script>
$(function() {
    var result = [
        {"id":"01","date":"2015/10/19 10:00"},
        {"id":"02","date":"2015/10/19 11:00"}
    ];
    for(var i in result){
        $("#hoge").append("<tr><td>" + result[i].id + "</td><td>" + result[i].date + "</td></tr>");
    }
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

- link
    - http://www.webopixel.net/javascript/91.html


### getJSONサンプル

hoge.html
```
<html lang="ja">
<head>
<meta charset="UTF-8" />
<script src="jquery-1.9.1.min.js"></script>
<script>
$( function() {
    $("#hoge").click(function(){
        $.getJSON("./data.json", function(data){
                   alert(data[0].value);
        });
    });
});
</script>
</head>
<body>
<input type="button" id="hoge" value="push"/>
</body>
</html>
```

data.json
```
[{"id":"1","value":"Hello json!"},{"id":"2","value":"Hello json2!"}]
```

※local環境だと下記エラーが出たため、Apache立てて/var/www/html 配下で動かした  
Cross origin requests are only supported for protocol schemes: http, data, chrome, chrome-extension, https, chrome-extension-resource.


### AngularJSとjQueryの違い

- AngularJSとjQueryの違いは何？  
    - AngularJS は内部にjQuery liteを組み込んでる。

- link
    -   http://postd.cc/how-is-angular-js-different-from-jquery/  