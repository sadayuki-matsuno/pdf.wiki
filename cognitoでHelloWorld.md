# cognitoでHelloWorld

## はじめに

参考

[Amazon Cognitoによる認証はSTSのweb identity federationとどう違うのか！？](http://dev.classmethod.jp/cloud/aws/cognito-identity-and-sts-web-identity-federation/#note-0-1)

[How to change facebook login button with my custom image](http://stackoverflow.com/questions/9810335/how-to-change-facebook-login-button-with-my-custom-image)

[Facebook access token server-side validation for iPhone app](http://stackoverflow.com/questions/5406859/facebook-access-token-server-side-validation-for-iphone-app)

[AWS Cognito（2）JavaScriptによるクライアントの実装](http://tech.blog.surbiton.jp/aws_cognito_2_javascript_client/)

[Cognitoで未認証ユーザーと認証ユーザー(Facebook)でそれぞれAWSリソースを操作してみる](http://qiita.com/toshihirock/items/d0a16ac245ac4fd5ab45)

[iOS Facebookアカウントを使ってCognitoでAWSヘアクセス!!](http://qiita.com/hmuronaka/items/982b08081c9b6fb99346)


AWSのリソースアクセスに認証をかけたくて、なおかつAWS以外の外部のサービスに頼りたくなくて、cognitoを利用する。

- やりたいこと
 - facebook認証確認
 - cognitoでfacebook認証
 - cognitoIDとによるアクセス可能なS３オブジェクト切り分け
 - トークンを利用してS3アクセス

## Cognito設定

* FacebookAppID作成
* Identity pool作成
* FacebookIDをIdentity poolに登録

## 単純なfacebook認証

* 以下のコードをbodyの中に追加

```js
<script>
  // This is called with the results from from FB.getLoginStatus().
  function statusChangeCallback(response) {
    console.log('statusChangeCallback');
    console.log(response);
    // The response object is returned with a status field that lets the
    // app know the current login status of the person.
    // Full docs on the response object can be found in the documentation
    // for FB.getLoginStatus().
    if (response.status === 'connected') {
      // Logged into your app and Facebook.
      testAPI();
    } else if (response.status === 'not_authorized') {
      // The person is logged into Facebook, but not your app.
      document.getElementById('status').innerHTML = 'Please log ' +
        'into this app.';
    } else {
      // The person is not logged into Facebook, so we're not sure if
      // they are logged into this app or not.
      document.getElementById('status').innerHTML = 'Please log ' +
        'into Facebook.';
    }
  }
  // This function is called when someone finishes with the Login
  // Button.  See the onlogin handler attached to it in the sample
  // code below.
  function checkLoginState() {
    FB.getLoginStatus(function(response) {
      statusChangeCallback(response);
    });
  }
  window.fbAsyncInit = function() {
  FB.init({
    appId      : '++++++++++++',
    xfbml      : true,
    version    : 'v2.5',
    status     : true,
    cookie     : true,  // enable cookies to allow the server to access 
  });
  // Now that we've initialized the JavaScript SDK, we call 
  // FB.getLoginStatus().  This function gets the state of the
  // person visiting this page and can return one of three states to
  // the callback you provide.  They can be:
  //
  // 1. Logged into your app ('connected')
  // 2. Logged into Facebook, but not your app ('not_authorized')
  // 3. Not logged into Facebook and can't tell if they are logged into
  //    your app or not.
  //
  // These three cases are handled in the callback function.
  FB.getLoginStatus(function(response) {
    statusChangeCallback(response);
  });
  };
  // Load the SDK asynchronously
  (function(d, s, id) {
    var js, fjs = d.getElementsByTagName(s)[0];
    if (d.getElementById(id)) return;
    js = d.createElement(s); js.id = id;
    js.src = "//connect.facebook.net/en_US/sdk.js";
    fjs.parentNode.insertBefore(js, fjs);
  }(document, 'script', 'facebook-jssdk'));
  // Here we run a very simple test of the Graph API after login is
  // successful.  See statusChangeCallback() for when this call is made.
  function testAPI() {
    console.log('Welcome!  Fetching your information.... ');
    FB.api('/me', function(response) {
      console.log('Successful login for: ' + response.name);
      document.getElementById('status').innerHTML =
        'Thanks for logging in, ' + response.name + '!';
    });
  }
</script>

<!--
  Below we include the Login Button social plugin. This button uses
  the JavaScript SDK to present a graphical Login button that triggers
  the FB.login() function when clicked.
-->

<fb:login-button scope="public_profile,email" onlogin="checkLoginState();">
</fb:login-button>

<div id="status">
</div>
```

## cognitoでfacebook認証

* 認証済みユーザのポリシー変更

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "mobileanalytics:PutEvents",
                "cognito-sync:*",
                "cognito-identity:*"
            ],
            "Resource": [
                "*"
            ]
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket",
                "s3:GetObject"
            ],
            "Resource": "arn:aws:s3:::YOUR_BUCKETNAME",
            "Condition": {
                "StringLike": {
                    "s3:prefix": "${cognito-identity.amazonaws.com:sub}*"
                }
            }
        }
    ]
}
```

必要なければ上側の同期処理のポリシーは削除してOK

`ListListBucket`は`arn`でバケットを指定しなくてはいけない。（Objectの指定はできない）

したがって、フォルダ単位でアクセス制御するには、Conditionを使う必要がある。

[creating IAM policy for Amazon S3](http://stackoverflow.com/questions/10528195/creating-iam-policy-for-amazon-s3)


* S3バケット作成

ポリシーに書いたバケットとフォルダを作成する。
`YOUR_BUCKETNAME/${cognito-identity.amazonaws.com:sub}`


* S3バケットのCORS設定

```xml
<CORSConfiguration>
    <CORSRule>
        <AllowedOrigin>*</AllowedOrigin>
        <AllowedMethod>GET</AllowedMethod>
        <MaxAgeSeconds>3000</MaxAgeSeconds>
        <AllowedHeader>*</AllowedHeader>
    </CORSRule>
</CORSConfiguration>
```

AllowedHeaderを編集

* 以下のコードを実装

```html
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<script src="https://code.jquery.com/jquery-1.8.2.min.js"></script>
<script src="https://sdk.amazonaws.com/js/aws-sdk-2.1.49.min.js"></script>
</head>
<body>
  <h1>
    hello world in pdf
  </h1>
  <div>
  </div>

<script>
  function getS3(token) {
    console.log("token : ",token);
    var awsRegion = "ap-northeast-1";
    var creds = new AWS.CognitoIdentityCredentials({
      IdentityPoolId: "ap-northeast-1:2a22378c-951b-47cf-b9c4-c0109b3da8fa",
      Logins: { 
        'graph.facebook.com': token
      }
    });
    AWS.config.update({
      region: awsRegion,
      credentials: creds
    });
    AWS.config.credentials.get(function(err) {
      if (!err) {
        console.log("Cognito Identity Id: " + AWS.config.credentials.identityId);
        var cognitoId = AWS.config.credentials.identityId;
        var s3 = new AWS.S3();
        var bucketName = 'matsuno-serverless'
        var params = {
          Bucket: bucketName,
          Prefix: cognitoId
        };
        s3.listObjects(params, function(err, data) {
          if (err) console.log('error!! : ',err, err.stack); // an error occurred
          else {
            contents = data['Contents']
            var response = {}
            for (var i = 0; i < contents.length; i++) {
              response[i] = {}
              response[i]['Name'] = contents[i]['Key'];
          }
          console.dir(response)
          }
        });
      }
    });
  };
  
  // This is called with the results from from FB.getLoginStatus().
  function statusChangeCallback(response) {
    console.log('statusChangeCallback');
    console.log(response);
    // The response object is returned with a status field that lets the
    // app know the current login status of the person.
    // Full docs on the response object can be found in the documentation
    // for FB.getLoginStatus().
    if (response.status === 'connected') {
      // Logged into your app and Facebook.
      getS3(response.authResponse.accessToken)
      testAPI();
    } else if (response.status === 'not_authorized') {
      // The person is logged into Facebook, but not your app.
      document.getElementById('status').innerHTML = 'Please log ' +
        'into this app.';
    } else {
      // The person is not logged into Facebook, so we're not sure if
      // they are logged into this app or not.
      document.getElementById('status').innerHTML = 'Please log ' +
        'into Facebook.';
    }
  }
  // This function is called when someone finishes with the Login
  // Button.  See the onlogin handler attached to it in the sample
  // code below.
  function checkLoginState() {
    FB.getLoginStatus(function(response) {
      statusChangeCallback(response);
    });
  }
  window.fbAsyncInit = function() {
  FB.init({
    appId      : '1691205811153691',
    xfbml      : true,
    version    : 'v2.5',
    status     : true,
    cookie     : true,  // enable cookies to allow the server to access 
  });
  // Now that we've initialized the JavaScript SDK, we call 
  // FB.getLoginStatus().  This function gets the state of the
  // person visiting this page and can return one of three states to
  // the callback you provide.  They can be:
  //
  // 1. Logged into your app ('connected')
  // 2. Logged into Facebook, but not your app ('not_authorized')
  // 3. Not logged into Facebook and can't tell if they are logged into
  //    your app or not.
  //
  // These three cases are handled in the callback function.
  FB.getLoginStatus(function(response) {
    statusChangeCallback(response);
  });
  };
  // Load the SDK asynchronously
  (function(d, s, id) {
    var js, fjs = d.getElementsByTagName(s)[0];
    if (d.getElementById(id)) return;
    js = d.createElement(s); js.id = id;
    js.src = "//connect.facebook.net/en_US/sdk.js";
    fjs.parentNode.insertBefore(js, fjs);
  }(document, 'script', 'facebook-jssdk'));
  // Here we run a very simple test of the Graph API after login is
  // successful.  See statusChangeCallback() for when this call is made.
  function testAPI() {
    console.log('Welcome!  Fetching your information.... ');
    FB.api('/me', function(response) {
      console.log('Successful login for: ' + response.name);
      document.getElementById('status').innerHTML =
      'Thanks for logging in, ' + response.name + '!';
    });
  }
</script>

<!--
  Below we include the Login Button social plugin. This button uses
  the JavaScript SDK to present a graphical Login button that triggers
  the FB.login() function when clicked.
-->

<fb:login-button scope="public_profile,email" onlogin="checkLoginState();">
</fb:login-button>

<div id="status">
</div>
</body>
</html>
```