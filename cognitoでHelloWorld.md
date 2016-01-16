# cognitoでHelloWorld

## はじめに

参考
[Amazon Cognitoによる認証はSTSのweb identity federationとどう違うのか！？](http://dev.classmethod.jp/cloud/aws/cognito-identity-and-sts-web-identity-federation/#note-0-1)

AWSのリソースアクセスに認証をかけたくて、なおかつAWS以外の外部のサービスに頼りたくなくて、cognitoを利用する。

- やりたいこと
 - facebook認証確認
 - facebook tokenをlambdaへ送信
 - lambdaでfacebookのvalidation
 - cognitoでfacebook認証
 - localstrageのkeyに使用するユーザ一意のHash値を生成して、cognitoIDとクライアントに送信する
 - トークンを利用してS3アクセス

## Cognito設定

* FacebookAppID作成
* Identity pool作成
* FacebookIDをIdentity poolに登録

