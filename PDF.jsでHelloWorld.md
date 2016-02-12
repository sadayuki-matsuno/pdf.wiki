# PDF.jsでHelloWorld

## はじめに

PDFを表示するのには、やはり今はやりのPDF.jsを使うほかない。

ということできちんと動くのか確認してみる

## 参考

- [スライド共有サービス sharedoc を作りました](http://blog.onk.ninja/2015/12/02/release-sharedoc)
- [pdf.jsを使いブラウザで見られるPDFスライド表示ツールを作った](http://efcl.info/2014/10/07/pdf-presentation/)
- [ryuzee/open-slideshare](https://github.com/ryuzee/open-slideshare)
- [PDF.js で遊んでみた ページの描画，テキスト・注釈の表示など](http://kichipoyo.hatenablog.com/entry/2013/11/21/223527)
- [pdf.js gh-pages](https://github.com/mozilla/pdf.js/tree/gh-pages/web)
- [pdf.js prenext](http://mozilla.github.io/pdf.js/examples/learning/prevnext.html)
- [PDF Reader in JavaScript](https://www.javascripting.com/view/pdf-js)
- [react-pdf](https://github.com/nnarhinen/react-pdf)
- [react-cavas](https://github.com/Flipboard/react-canvas)

## install 

```bash
$ npm install pdfjs-dist node-ensure --save
```

## 全件取得そのまま表示（負荷超高い）

```js

import React, { PropTypes } from 'react'
import { connect } from 'react-redux'
import classes from './Preview.scss'
import path from 'path'
import { PDFJS } from 'pdfjs-dist'

function mapStateToProps (state) {
}

export class View extends React.Component {
  static propTypes = {
  };

_loadPDFDocument (byteArray) {
  PDFJS.getDocument(byteArray).then(this._onDocumentComplete)
}

renderPage(page) {
  let scale = 1.0
  setTimeout(() => {
    var canvas = document.getElementById("game");
    let context = canvas.getContext('2d')
    let viewport = page.getViewport(scale)
    canvas.height = viewport.height
    canvas.width = viewport.width
    let renderContext = {
      canvasContext: context,
      viewport: viewport
    }
    page.render(renderContext)
  })
}

renderPages(pdfDoc) {
  for(let num = 1; num <= pdfDoc.numPages; num++) {
    pdfDoc.getPage(num).then(function aaa(page) {
      let scale = 1.0
      setTimeout(() => {
        var canvas = document.createElement('canvas');
        var canvasContainer = document.getElementById("canvas-container");
        let context = canvas.getContext('2d')
        let viewport = page.getViewport(scale)
        canvas.height = viewport.height
        canvas.width = viewport.width
        let renderContext = {
          canvasContext: context,
          viewport: viewport
        }
        canvasContainer.appendChild(canvas)
        page.render(renderContext)
      })

    })
  }
}

componentDidMount() {
  let fileContent = this.props.fileContent
  PDFJS.disableWorker = true;
  PDFJS.getDocument(this.props.fileUrl).then(this.renderPages)
}


render () {
  const { scale, page, loading, fileContent, fileUrl } = this.props
  return (<div id={'canvas-container'} className={classes['canvas-container']} ref={'pdf'}></div>)
}
```