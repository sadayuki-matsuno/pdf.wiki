# 20150113_serverlessでHelloWorld

参考

Github : [serverless/serverless](https://github.com/serverless/serverless)

公式HP : [serverless document](http://docs.serverless.com/v0/docs)

## 環境設定

* install awscli and node(npm)

## Serverless

```bash:console
$ npm install serverless -g
```

* プロジェクト作成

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

* module作成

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

* deploy 

```bash:console
$ serverless function deploy

Serverless: Successfully deployed functions in "development" to the following regions: ap-northeast-1
```

* set endpoint

```bash:console
$ serverless endpoint deploy

Serverless: Deploying endpoints in "development" to the following regions: ap-northeast-1
Serverless: Successfully deployed endpoints in "development" to the following regions:
Serverless: ap-northeast-1 ------------------------
Serverless:   GET - https://88kzy3jl65.execute-api.ap-northeast-1.amazonaws.com/development/greetings/hello
```

* API test

```bash:console
https://88kzy3jl65.execute-api.ap-northeast-1.amazonaws.com/development/greetings/hello

{"message":"Your Serverless function ran successfully!"}
```

* S3のバケット一覧取得

lambdaにs3閲覧用のポリシーを付与する。

```js
$ vim $PROJECT_HOME/back/modules/greetings/lib/index.js

/**
 * Lib
 */

module.exports.respond = function(event, cb) {

  var AWS = require("aws-sdk");
  AWS.config.region = "ap-northeast-1";
  var s3 = new AWS.S3({ apiVersion: '2006-03-01' });

  var lambdaMsg
  var bucket = {};
  s3.listBuckets(function(err, data) {
    if (err) { console.log("Error:", err); }
    else {
      for (var index in data.Buckets) {
        bucket[index] = data.Buckets[index];
        console.log("Bucket: ", bucket[index].Name, ' : ', bucket[index].CreationDate);
      }
    }
    var response = bucket;
    return cb(null, response);
  });
};
```

jsはやはり非同期処理が面倒なので、きちんとコールバックを考えて実装する必要がある。