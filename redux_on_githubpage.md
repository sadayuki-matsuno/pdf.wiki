# redux_on_githubpage

サンプルがありすぎて何をやればいいかわからない。

やりたいことは以下の通り

1. Redux
1. ES6
1. static compile（github pagesを使いたいから）
1. SCSS
1. 変更監視、即時反映

## サンプル選び

[davezuko/react-redux-starter-kit](https://github.com/davezuko/react-redux-starter-kit#getting-started)

ぱっと見、全部できそうなのでやってみる。

* ダウンロード

```bash
$ git clone https://github.com/davezuko/react-redux-starter-kit
```

* 自動更新

```bash
$ npm start
```

これで`localhost:3000`にアクセスすれば、編集を監視して表示してくれる。

* install module

```bash
$ cd react-redux-starter-kit
$ npm install
```

* routing

今回は、`****.github.io/redux-sample`にしたいので、それ用の編集をする。

```js
$ vim react-redux-starter-kit/src/routes/index.js

  import React from 'react'
  import { Route, IndexRoute, Redirect } from 'react-router'

  // NOTE: here we're making use of the `resolve.root` configuration
  // option in webpack, which allows us to specify import paths as if
  // they were from the root of the ~/src directory. This makes it
  // very easy to navigate to files regardless of how deeply nested
  // your current file is.
  import CoreLayout from 'layouts/CoreLayout/CoreLayout'
  import HomeView from 'views/HomeView/HomeView'
  import NotFoundView from 'views/NotFoundView/NotFoundView'

  export default (
   <Route path='/redux-sample' component={CoreLayout}>  //ここ編集！！！
      <IndexRoute component={HomeView} />
      <Route path='/404' component={NotFoundView} />
      <Redirect from='*' to='/404' />
    </Route>
  )
```

```js
$ vim react-redux-starter-kit/src/views/NotFoundView/NotFoundView.js

  import React from 'react'
  import { Link } from 'react-router'

  export class NotFoundView extends React.Component {
    render () {
      return (
        <div className='container text-center'>
          <h1>This is a demo 404 page!</h1>
          <hr />
         <Link to='/redux-sample'>Back To Home View</Link> //ここ編集！！
        </div>
      )
    }
  }

  export default NotFoundView
```

* 静的ファイルにコンパイル

```bash
$ NODE_ENV=production npm run compile
```

`dist`以下にコンパイルされたファイルが作成される。

これをgithub pageにpushすれば、OK

思っていたことができたので、これで決まり！

## デプロイの自動化

circleciを使って、コミット時に`dist`以下を`gh-pages`にコミットしたい。

いろいろ試したところ、以下のような手順が良さそう

1. branchを3つ作成(master dev gh-pages)
1. devで開発、pushでcircleciのテスト発動
1. masterにmergeした時にcircleciでテストして、buildして、gh−pagesにpushする

* circleciの設定

`自分のリポジトリを登録` -> `Project Settings` -> `Checkout SSH Keys` -> `w/ Github`

* devのcircle.yml

```yml
general:
  branches:
    ignore:
      - gh-pages

machine:
  node:
    version: 5.1.0
  timezone: Asia/Tokyo

dependencies:
  pre:
    - git config --global user.name "CircleCI"
    - git config --global user.email "circleci@example.com"

test:
  override:
    - npm test

deployment:
  production:
    branch: master
    commands: 
      - git clone -b dev git@github.com:sadayuki-matsuno/redux-sample.git dev
      - cd dev && git submodule add -f -b gh-pages git@github.com:sadayuki-matsuno/redux-sample.git dist
      - cd dev && npm install
      - rm -rf dev/dist/*
      - cd dev && NODE_ENV=production npm run compile
      - cd dev/dist && git add -A
      - cd dev/dist && git commit -m "[ci skip] publish"
      - cd dev/dist && git push origin gh-pages
```

工夫した点はやはり`submodule`。

普通にsubmodule登録して、`git clone --recursive`やっても、TOPリビジョンだけフェッチされるだけで、gitコマンドがうまく機能なかった。

なので、`gitignore`に`dist`、`.gitmodule`を登録して、gitとして管理しないことにして、毎回`git submodule add -f`をやって、ちゃんとgitリポジトリをcloneすることにした。

こうすることによって、`dev`と`gh-pages`が包含の関係にありながら、互いに独立したgitリポジトリになれる。