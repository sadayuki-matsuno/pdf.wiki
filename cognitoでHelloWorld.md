# cognitoでHelloWorld

## はじめに

参考

[Amazon Cognitoによる認証はSTSのweb identity federationとどう違うのか！？](http://dev.classmethod.jp/cloud/aws/cognito-identity-and-sts-web-identity-federation/#note-0-1)

[How to change facebook login button with my custom image](http://stackoverflow.com/questions/9810335/how-to-change-facebook-login-button-with-my-custom-image)

[Facebook access token server-side validation for iPhone app](http://stackoverflow.com/questions/5406859/facebook-access-token-server-side-validation-for-iphone-app)

[AWS Cognito（2）JavaScriptによるクライアントの実装](http://tech.blog.surbiton.jp/aws_cognito_2_javascript_client/)

[Cognitoで未認証ユーザーと認証ユーザー(Facebook)でそれぞれAWSリソースを操作してみる](http://qiita.com/hmuronaka/items/982b08081c9b6fb99346)



AWSのリソースアクセスに認証をかけたくて、なおかつAWS以外の外部のサービスに頼りたくなくて、cognitoを利用する。

- やりたいこと
 - facebook認証確認
 - facebook tokenをlambdaへ送信
 - lambdaでfacebookのvalidation
 - cognitoでfacebook認証
 - localstrageのkeyに使用するユーザ一意のHash値を生成して、cognitoIDとクライアントに送信する
 - トークンを利用してS3アクセス
 - [Feature] ユーザごとにアクセスするS3を分ける

## Cognito設定

* FacebookAppID作成
* Identity pool作成
* FacebookIDをIdentity poolに登録
