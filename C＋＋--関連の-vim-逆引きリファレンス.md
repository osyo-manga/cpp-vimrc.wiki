#### コード補完

詳細は __[コード補完プラグイン](https://github.com/osyo-manga/cpp-vimrc/wiki/%E3%82%B3%E3%83%BC%E3%83%89%E8%A3%9C%E5%AE%8C%E3%83%97%E3%83%A9%E3%82%B0%E3%82%A4%E3%83%B3)__ を参照して下さい。

* __[YouCompleteMe](https://github.com/Valloric/YouCompleteMe)__
 * Clang を使用したコード補完
 * 自分で C++ のソースコードをビルドする必要がある
* __[clang_complete](https://github.com/Rip-Rip/clang_complete)__
 * libclang を使用したコード補完
 * `+python` と libclang の動的ライブラリが必要
* __[marching.vim](https://github.com/osyo-manga/vim-marching)__
 * clang のコンパイラコマンドを利用したコード補完
 * libclang がなくても clang コマンドが使用できれば利用可能
* __[snowdrop.vim](https://github.com/osyo-manga/vim-snowdrop)__ + __[neocomplete.vim](https://github.com/Shougo/neocomplete.vim)__
 * snowdrop.vim は libclang を利用した C++ の便利プラグイン
 * コード補完を利用する場合は neocomplete.vim を利用する
 * 実装や必要な動作環境は clang_complete と同等
* __[katatsumuri_complete](https://github.com/marionette-of-u/katatsumuri_complete)__
 * __[Vim / C++ Omni 補完 3 分クッキング - 月曜日に至る病](http://uwanosora.hatenablog.jp/entry/2013/08/28/022125)__


#### 自動インデントをオフにする

```vim
set nocindent
```

#### % で移動する括弧の構成に <> を追加する

```vim
set matchpairs+=<:>
```

#### 定義/宣言位置へ移動する

* __[snowdrop.vim](https://github.com/osyo-manga/vim-snowdrop)__
 * `:SnowdropGotoDefinition`

#### アウトラインの表示

* __[unite.vim](https://github.com/Shougo/unite.vim)__ + __[unite-outline](https://github.com/Shougo/unite-outline)__
 * `:Unite outline`
* __[unite.vim](https://github.com/Shougo/unite.vim)__ + __[snowdrop.vim](https://github.com/osyo-manga/vim-snowdrop)__
 * `:Unite snowdrop/outline`

#### インクルードヘッダーの挿入

* __[stargate.vim](https://github.com/osyo-manga/vim-stargate)__

#### コードを実行し、結果を Vim に出力する

* __[quickrun.vim](https://github.com/thinca/vim-quickrun)__
 * __[quickrun.vim について語る - C++でゲームプログラミング](http://d.hatena.ne.jp/osyo-manga/20130311/1363012363)__
* __[wandbox-vim](https://github.com/rhysd/wandbox-vim)__

#### インクルード時にファイル名の補完

* __[neocomplete.vim](https://github.com/Shougo/neocomplete.vim)__
 * #include 時にヘッダーファイル名の補完を行う

#### コメントアウト

* __[caw.vim](https://github.com/tyru/caw.vim)__


#### シンタックスハイライト

* __[cpp-vim](https://github.com/vim-jp/cpp-vim)__
 * C++ の最新版のシンタックス
 * 一部を除いて Vim 7.4 に取り込み済み
* __[STL-Syntax](https://github.com/Mizuchi/STL-Syntax)__
 * C++11/14 の STL のシンタックス
 * STL の関数名等がシンタックスとして追加される

#### auto 型を表示する

* __[vim-snowdrop](https://github.com/osyo-manga/vim-snowdrop)__
* `:SnowdropEchoTypeof`
* ![](http://gyazo.com/0a311d095db7e8c7710ec1e48c48bf36.png)