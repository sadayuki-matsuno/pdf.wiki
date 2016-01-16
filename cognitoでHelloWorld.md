# cognitoでHelloWorld

## はじめに

AWSのリソースアクセスに認証をかけたくて、なおかつAWS以外の外部のサービスに頼りたくなくて、cognitoを利用する。

- やりたいこと
 - cognitoでfacebook or IAM or Github認証
 - STSと連携してトークン吐き出し
 - トークンを利用してS3アクセス

