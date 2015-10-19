
### JQuery サンプル

HTML

    <div id="hoge">sample</div>

JS

    $('#hoge').css('border','3px solid red');
    $('#hoge').text('changed!');
    $('#hoge').fadeToggle();

- link  
    - https://app.codegrid.net/entry/jquery-introduction

### JQuery 埋め込み

    <script type="text/javascript" src="jquery-1.9.1.min.js"></script>

### JQuery 文法

pure js

    document.getElementById("test").innerHTML = "hello world!";

jqueru

    $("#test").text("hello world!");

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


### JSONサンプル

```
<html>
<head>
<script type="text/javascript" src="jquery-1.9.1.min.js"></script>
<script type="text/javascript">
$(function(){
    var data = [
            {"id": "01","name": "yamada"},
            {"id": "02","name": "satoh"},
    ];
    for(var i in data){
    	$("body").text($("body").text() + " " +  data[i].name);
    }
});
</script>
</head>
<body>
</body>
</html>
```

- link
    - http://www.webopixel.net/javascript/91.html



### AngularJSとjQueryの違い

- AngularJSとjQueryの違いは何？  
    - AngularJS は内部にjQuery liteを組み込んでる。

- link
    -   http://postd.cc/how-is-angular-js-different-from-jquery/  