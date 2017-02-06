#Linux版インストール手順

## 0. 前提条件
ここでは[CentOS 7](https://www.centos.org/)を対象とします。
パッケージ管理のコマンドはご利用のディストリビューション毎に読み替えて実行してください。

ここでは各種ファイルの設置先は以下のパスとします。

|パス|概要|
|---|---|
|/usr/local/include|ヘッダーファイル|
|/usr/local/lib|ライブラリファイル|
|/usr/local/bin|実行ファイル（コンパイラ等）|
|/usr/local/|設定ファイル（config等）|


## 1. 外部ライブラリのインストール

### 1.1.  GMPのインストール

* yumコマンドを利用して実行します。<BR>
`# yum install -y gmp-devel`


### 1.2.  ncursesのインストール

* yumコマンドを利用して実行します。<BR>
`# yum install -y ncurses-devel`

## 2. opensource COBOLのインストール

* githubからチェックアウトしたもの、もしくはOSSコンソーシアムの[HP](http://www.osscons.jp/osscobol/download/)からダウンロードしたファイルを展開します。<BR>
ここでは作業用ディレクトリとして`/tmp/oscobol`を作成したものとします。<BR>
`# cd /tmp/oscobol`<BR>
`# git clone -b v1.5.1J https://github.com/opensourcecobol/opensource-cobol.git`<BR>
または<BR>
`# cd /tmp/oscobol`<BR>
`# wget https://www.osscons.jp/osscobol/files/?action=cabinet_action_main_download&block_id=414&room_id=21&cabinet_id=11&file_id=380&upload_id=759`<BR>
`# tar zxvf opensource-cobol-1.5.1J.tar.gz -C opensource-cobol`<BR>

* vbisamのインストールを行います。vbisamのフォルダへ移動し、makeを行います<BR>
`# cd opensource-cobol/vbisam`<BR>
`# make`<BR>
`# make install`<BR>

* opensource-cobolのディレクトリに戻り、opensouce-cobolのmakeを行います<BR>
`# cd ../`<BR>
`# make`<BR>
`# make install`<BR>

* 正しくmakeできたか確かめるため、テストパッケージを実行します。<BR>
`# make check`<BR>
`---(省略)---`<BR>

* cobcコマンドが実行できればインストールは完了です。<BR>
`# cobc -V`<BR>
`opensource COBOL 1.5.1J`<BR>
`OSS Consortium's patched version of OpenCOBOL1.1(Feb.06 2009)`<BR>
`----`<BR>
`cobc (opensource COBOL) 1.5.1.0`<BR>
`Copyright (C) 2001-2009 Keisuke Nishida / Roger While`<BR>
`Built    Dec 07 2016 09:44:58`<BR>
`Packaged Feb 06 2009 10:30:55 CET`
