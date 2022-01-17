- [📁app](#app)
  - [📁_locales](#app_locales)
  - [📁res](#appres)
  - [📁src](#appsrc)
    - 📁auto-login
    - [📁browser-action-popup](#appsrcbrowser-action-popup)
    - [📁common](#appsrccommon)
      - [📁config](#appsrccommonconfig)
      - 📁polyfills
      - 📁react
      - [📁todo-list](#appsrccommontodo-list)
      - 📁util
      - [📁waseda](#appsrccommonwaseda)
      - error.ts
    - [📁course-overview](#appsrccourse-overview)
    - [📁options-page](#appsrcoptions-page)
    - 📁others
    - 📁quiz
    - [background.ts](#appsrcbackgroundts)
  - [manifest.json](#appmanifestjson)
- [📁dist](#dist)
- 📁node_modules
- [📁packages](#packages)
- 📁readme-images
- [.env](#env)
- .eslintrc.js
- .gitignore
- .prettierrc
- [firefox-updates.json](#firefox-updatesjson)
- [LICENSE](#LICENSE)
- package-lock.json
- package.json
- README.md
- tsconfig.json
- [webextension-toolbox.config.js](#webextension-toolboxconfigjs)



### app
このディレクトリの中にあるファイルがコンパイルされ、コンパイル結果はdistディレクトリに出力される。`.js`、`.json`、`.ts`、`.tsx`ファイル以外はそのままdistディレクトリにコピーされる。

### app/_locales
言語ファイル。[詳細](https://developer.mozilla.org/ja/docs/Mozilla/Add-ons/WebExtensions/Internationalization)

### app/res
画像、動画など。

### app/src
設定画面のグループ分けと同じ感じでディレクトリを分けているが、微妙な気がしてきた。

### app/src/browser-action-popup
ブラウザのツールバーにあるBetter Waseda Moodleアイコンをクリックした時にでてくるやつのソースコード。

### app/src/common
いろんなところで使いそうな機能を入れる場所。GUIと関係ない内部処理もここに入れようとしている。

### app/src/common/config
Better Waseda Moodleの設定を管理する部分。設定の他にもブラウザ間で同期したいデータはここで管理する。

### app/src/common/todo-list
ToDoリスト(ポップアップにでてくるやつ)。

### app/src/common/waseda
早稲田のサーバーとやりとりする処理とかはここに書きたいと思っている。

### app/src/course-overview
コース概要（Moodleのトップ画面）を弄る機能。

### app/src/options-page
Better Waseda Moodleの設定画面。

### app/src/background.ts
[バックグラウンドスクリプト](https://developer.mozilla.org/ja/docs/Mozilla/Add-ons/WebExtensions/Anatomy_of_a_WebExtension#background_scripts)のメインモジュール(?)。このファイル内で裏で動かしたい処理の初期化をする。

### app/manifest.json
拡張機能の[マニフェストファイル](https://developer.mozilla.org/ja/docs/Mozilla/Add-ons/WebExtensions/manifest.json)。[WebExtension Toolbox](https://github.com/webextension-toolbox/webextension-toolbox)の機能で、`__chrome|edge__hogehoge`みたいなキーはChromeとOpera向けにビルドしたときだけ`hogehoge`として出力される。

### dist
コンパイル結果がここに出力される。デバッグ時はここからブラウザに読み込ませると良い。

### packages
`npm run build hoge`するとここにChrome ウェブストアとかにアップロードするZIPファイルができる。

### .env
`process.env.hogehoge`の値を書く。

### firefox-updates.json
Firefox版はaddons.mozilla.orgではなくGitHub上で公開しているので、ここに更新情報を書く。[詳細](https://extensionworkshop.com/documentation/manage/updating-your-extension/)

### LICENSE
みんな大好きMITライセンス

### webextension-toolbox.config.js
[WebExtension Toolbox](https://github.com/webextension-toolbox/webextension-toolbox)の設定。webpackですね。