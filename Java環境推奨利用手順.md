# システム制御実習室Java環境の推奨利用手順
(もちろん秀丸もEclipseも使えます)

※最新のVSCodeでJava Extension Packを利用するには、[OpenJDK 11](https://developers.redhat.com/products/openjdk/download)以上のインストールが必要です。銀PC(HP)は標準で利用可能です。

## 最初の一回のみ

- Zドライブ（または自PCの任意の場所）に講義用フォルダを作成する
- デスクトップの「`Visual Studio Code`」ショートカットを起動
- `[Ctrl]+[Shift]+[X]`キーで「Extensions」サイドバーを開く
- 「EXTENSIONS」サイドバー上部「`Search Extensions in ...`」に「`Japanese`」ぐらい入力して、出てきた「Japanese Language Pack for Visual Studio Code」の「`Install`」ボタンを押す
    - ギアボタン表示ならインストール済み、以下も同じ
- インストールが終わるとウィンドウ右下に「`Restart Now`」ボタンが出るのでそれを押す
    - 上の手順で「Install」ボタンがなかった場合は「X」ボタンで閉じて、再度開く
- 再度、`[Ctrl]+[Shift]+[X]`キーで「Extensions」サイドバーを開く
- 「EXTENSIONS」サイドバー上部「`Search Extensions in ...`」に「`Java Extension`」ぐらい入力して、出てきた「Java Extension Pack」の「`Install`」ボタンを押す
- 「Do you want to exclude～～」には「`Exclude in workspace`」ボタンでよい。以降も同じ。（または使い方に応じて選ぶ）
- `[Ctrl]+[,]`で「設定」を開く
- 「Files: Auto Save」の項目を「`onFocusChange`」に変更する
  - ファイルはフォーカスを失うと自動的に保存される（別のウィンドウやペインへクリック等で移る、右クリックする等）
- 「ファイル」メニューから「`フォルダーを開く`」を選択する
- 先ほど作成した講義用フォルダーを選択し「`フォルダーの選択`」ボタンを押す

## Hello World

- VSCodeを開くと前回編集していたフォルダ/ワークスペースから再開する
  - 複数講義で利用する場合は、ワークスペースで管理したほうが良い
  - メニューが英語で表示されたら一度閉じてもう一度開く
- `[Ctrl]+[Shift]+[E]`キーで「エクスプローラー」サイドバーを開く
- フォルダー名横のあたりにマウスカーソルを持っていくと4つのボタンがポップアップするので、その一番左「`新しいファイル`」を選択
- ファイル名入力待ちになるので、「`HelloWorld.java`」か何かにする
- ファイルが開くと一緒に「Java Overview」も一緒に湧くので、ページ下部の「Show overview page when using Java」のチェックを外して閉じる（さもないと毎回出てウザい）
- 「`c`」と入力すると、「class」というコードヒントが4件ぐらい並ぶ。その中の（おそらく）上から2つ目、四角だが下だけ点線（コードスニペット）の「class」を選択すると、ズバッと書かれる
- 続いて「`main`」と入力するとまた「main」のコードスニペットが出るので一番上を選択する。この時`[TAB]`キーで選択すると覚えておくとよい。ズバッと書かれる
- 「`system[TAB].out.pri[TAB]`」ぐらいで基本部分が書けるのでカッコの中を`"Hello World"`にする
- mainメソッド上部に「Run | Debug」というリンクが自動的に表示されるので、「`Run`」を押す
  - Java Language Serverが起動していないと使えないので、ちょっとリンクの表示までに時間がかかる場合もあり
  - エディタ右上の▶再生ボタンやコンテキストメニュー（右クリック）からも可能
- 画面下部に「Java Process Console」が開いて実行される