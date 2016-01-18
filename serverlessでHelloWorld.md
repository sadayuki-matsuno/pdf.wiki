# serverlessでHelloWorld

参考

Github : [serverless/serverless](https://github.com/serverless/serverless)

公式HP : [serverless document](http://docs.serverless.com/v0/docs)

## 環境設定

* install awscli and node(npm)

## Serverless

```bash:console
$ npm install serverless -g
```

### プロジェクト作成

```bash:console
$ matsunosadayuki@mac % serverless project create
 _______                             __
|   _   .-----.----.--.--.-----.----|  .-----.-----.-----.
|   |___|  -__|   _|  |  |  -__|   _|  |  -__|__ --|__ --|
|____   |_____|__|  \___/|_____|__| |__|_____|_____|_____|
|   |   |             The Serverless Application Framework
|       |                         serverless.com, v.0.0.15
`-------'
Serverless: Enter a project name:  (serverlessN1ijfmkdx) helloworld
Serverless: Enter a project domain (used for serverless regional bucket names):  (myapp.com) hello.com
Serverless: Enter an email to use for AWS alarms:  (me@myapp.com) hello@mail.com
Serverless: Select a region for your project:
    us-east-1
    us-west-2
    eu-west-1
  > ap-northeast-1
Serverless: Select an AWS profile for your project:
  > default
Serverless: Folder helloworld already exists, changing project name to helloworldNymaM7ye
Serverless: Creating a project region bucket on S3: serverless.apnortheast1.hello.com...
Serverless: Creating CloudFormation Stack for your new project (~5 mins)...
Serverless: Successfully created project: helloworldNymaM7ye
```

この時点でcloudformation経由で以下のものが作成される。

- IAM Group
- IAM Role
- IAM Policy
- IAM Instance Profile
- Cloudformation Stack

### module作成

```bash:console
$ cd helloworldNymaM7ye
$ serverless module create -m greetings -f hello
Serverless: Successfully created function: "hello"
Serverless: Installing "serverless-helpers" for this module via NPM...
greetings@0.0.1 $HOME/helloworldNymaM7ye/back/modules/greetings
└─┬ serverless-helpers-js@0.0.3
  └── dotenv@1.2.0

Serverless: Successfully created new serverless module "greetings" with its first function "hello"
```

### deploy 

```bash:console
$ serverless function deploy

Serverless: Successfully deployed functions in "development" to the following regions: ap-northeast-1
```

### set endpoint

```bash:console
$ serverless endpoint deploy

Serverless: Deploying endpoints in "development" to the following regions: ap-northeast-1
Serverless: Successfully deployed endpoints in "development" to the following regions:
Serverless: ap-northeast-1 ------------------------
Serverless:   GET - https://++++++++.execute-api.ap-northeast-1.amazonaws.com/development/greetings/hello
```

### API test

```bash:console
https://++++++++.execute-api.ap-northeast-1.amazonaws.com/development/greetings/hello

{"message":"Your Serverless function ran successfully!"}
```

### S3のobject一覧取得

* lambdaにs3閲覧用のポリシーを付与する。
* lambdaファンクションを以下のように編集

```js
$ vim $PROJECT_HOME/back/modules/greetings/lib/index.js

/**
 * Lib
 */

module.exports.respond = function(event, cb) {

  var AWS = require("aws-sdk");
  AWS.config.region = "ap-northeast-1";
  var s3 = new AWS.S3({ apiVersion: '2006-03-01' });
  var bucketName = 'YOUR_BUCKETNAME'

  var params = {Bucket: bucketName};
  s3.listObjects(params, function(err, data) {
    if (err) console.log(err, err.stack); // an error occurred
    else {
      contents = data['Contents']
      var response = {}
      for (var i = 0; i < contents.length; i++) {
        response[i] = {}
        response[i]['Name'] = contents[i]['Key'];
      }
      return cb(null, response);
    }
  });
};
```

jsはやはり非同期処理が面倒なので、きちんとコールバックを考えて実装する必要がある。

* https://++++++++.execute-api.ap-northeast-1.amazonaws.com/development/greetings/helloにアクセス

### CORS対応

このまま、サイト側でAjaxを叩いても、CORSでデータが取得できなくなっている。
したがって、プラグインを利用してCORS対策を行わなければならない。

参考
[joostfarla/serverless-cors-plugin](https://github.com/joostfarla/serverless-cors-plugin)

公式でも利用を推奨している上記のプラグインを使用する。

* ダウンロード

```bash
$ cd $PROJECT_ROOT/plugins
$ npm install --save serverless-cors-plugin
```

* プラグイン使用の設定

```json
$ vim $PROJECT_ROOT/s-project.json

"plugins": [
  {
    "path": "serverless-cors-plugin"
  }
]
```

* 対象ファンクション（モジュール）の設定

```json
$ vim $PROJECT_ROOT/back/modules/greetings/hello/s-function.json

"custom": {
  "cors": {
    "allowOrigin": "*",
    "allowHeaders": ["Content-Type", "X-Amz-Date", "Authorization", "X-Api-Key"]
  }
}
```

* 設定反映
```bash
$ serverless function deploy
$ serverless endpoint deploy
```

* 設定確認

`API Gateway -> resource -> hello -> option`が作成されていればOK`

* サイトのhtmlを以下のように編集

```html
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<script src="https://code.jquery.com/jquery-1.8.2.min.js"></script>
<script>
var open = {}
$.ajax({
  type: 'GET',
  contentType: 'application/json',
  url: 'https://+++++++++.execute-api.ap-northeast-1.amazonaws.com/development/greetings/hello',
  dataType: 'json',
  success: function(data) {
    console.log("success!");
    Object.keys(data).forEach(function(key) {
      var value = this[key]
      console.log(value.Name.toString())
      $p = $('<p>').text(value.Name.toString());
      $('div').append($p);
    }, data);
    open = data
  },
  error:function() {
    console.log("failure");
  }
});
</script>
</head>
<body>
  <h1>
    hello world in pdf
  </h1>
  <div>
  </div>
</body>
</html>
```

これでデータの一覧（S3バケット一覧）が表示される。


## POST function作成

* 既存モジュールにファンクション作成

```bash
$ sls function create -m greetings -f  postex
```

* 対象ファンクションの設定

```json
$ vim $PROJECT_ROOT/back/modules/greetings/hello/s-function.json

"method": "POST", 
..............

"custom": {
  "cors": {
    "allowOrigin": "*",
    "allowHeaders": ["Content-Type", "X-Amz-Date", "Authorization", "X-Api-Key"]
  }
}
```

CORS対応と、メソッドの変更

* post.js作成

参考

[Question: CRUD Best practices](https://github.com/serverless/serverless/issues/398)

```js
$ vim $PROJECT_HOME/back/modules/greetings/lib/post.js

module.exports.retrieve = function(event, cb) {
  var response = event
  return cb(null, response);
};
```

送られてきたjsonをそのまま返すだけ

* handler.js書き換え

```js
$ vim $PROJECT_HOME/back/modules/greetings/postex/handler.js

var lib = require('../lib/post.js');

module.exports.handler = function(event, context) {
  lib.retrieve(event, function(error, response) {
    return context.done(error, response);
  });
};
```

* deploy
```bash
$ sls function deploy # select postex
$ sls endpoint deploy # select postex

 https://++++++++++.execute-api.ap-northeast-1.amazonaws.com/development/greetings/postex
```

* サイトのhtmlを以下のように編集

```html
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<script src="https://code.jquery.com/jquery-1.8.2.min.js"></script>
<body>
  <script>
    $.ajax({
    type: 'POST',
    contentType: 'application/x-www-form-urlencoded',
    url: 'https://88kzy3jl65.execute-api.ap-northeast-1.amazonaws.com/development/greetings/postex',
    dataType: 'json',
    data: JSON.stringify({ "key" : "value" }),
    success: function(response) {
      console.log("success!");
      Object.keys(response).forEach(function(key) {
        console.dir("key")
        console.dir(key)
        console.dir("response")
        console.dir(response)
        var value = this[key];
        console.log(value.Name);
        $p = $('<p>').text(value.Name);
        $('div').append($p);
      }, response);
      open = response
    },
    error:function() {
      console.log("failure");
    }
  });
  </script>
</body>
</html>
```


OK