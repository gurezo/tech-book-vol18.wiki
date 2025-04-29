## 技術書典18 作成メモ

### 環境 セットアップ

#### npm インストール

```
$ npm install honkit gh-pages
```

#### スクリプト追加

cf．package.json

```
  "scripts": {
    "init": "honkit init",
    "start": "honkit serve",
    "build": "honkit build",
    "pdf": "honkit pdf",
    "publish": "gh-pages -d _book -m 'Auto publish book'"
  },
```




### pdf 化について
#### calibre をダウンロード
https://calibre-ebook.com/ja/download_osx

#### calibre のパス設定

```
$ sudo ln -s /Applications/calibre.app/Contents/MacOS/ebook-convert /usr/local/bin
```