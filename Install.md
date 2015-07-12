## 0. 前提条件
[Visual Studio](https://www.microsoft.com/ja-jp/dev/default.aspx)をインストールして下さい。
エディションはどれでも問題ありません。

ここでは各種ファイルの設置先は以下のパスとします。

|パス|概要|
|---|---|
|D:\osscobol\include|ヘッダーファイル|
|D:\osscobol\lib|DLL|
|D:\osscobol\bin|実行ファイル（コンパイラ等）|
|D:\osscobol\share|設定ファイル（config等）|

## 1. 外部ライブラリのインストール

### 1.1.  MPIRのインストール

* [MPIR](http://mpir.org/)のページからダウンロードをします。

* 圧縮ファイルの展開後"build.vc10\mpir.sln"をVisual Studioで開きます
![mpirディレクトリ](https://github.com/nor51010/opensource-cobol/wiki/image/mpir/mpir-dir.png)

* 自分の環境に合わせて[Win32/x64]を選択します。
* ビルドする対象は「dll_mpir_gc」のため、プロジェクトを選択します。
![mpir_vc1](https://github.com/nor51010/opensource-cobol/wiki/image/mpir/mpir-vc1.jpg)

* メニューのビルドからプロジェクトのビルドを選択します。
![mpir_vc2](https://github.com/nor51010/opensource-cobol/wiki/image/mpir/mpir-vc2.jpg)

* ビルド状況が出力され、問題がなければ正常終了が表示されます。
![mpir_vc3](https://github.com/nor51010/opensource-cobol/wiki/image/mpir/mpir-vc3.jpg)

* MPIRを展開したディレクトリ直下の「dll\アーキテクチャ\コンフィグ」ディレクトリにヘッダーとDLLが作成されます。
* 今回はx64とreleaseを選択しています。
![mpir_result](https://github.com/nor51010/opensource-cobol/wiki/image/mpir/mpir-result.jpg)

* それぞれを所定の位置に置きます。D:\osscobol\libにmpir.dllを、D:\osscobol\includeにgmp.hを設置します。
![mpir_lib](https://github.com/nor51010/opensource-cobol/wiki/image/mpir/mpir-lib.jpg)


### 1.2.  PDcursesのインストール

* [MPIR](http://pdcurses.sourceforge.net/)のページからダウンロードをします。

* 圧縮ファイルの展開します。
![ダウンロードファイル](https://github.com/nor51010/opensource-cobol/wiki/image/pdcurses/download.jpg)

* Visual Studioの開発者コマンドプロンプトを開きます。
![開発者コマンドプロンプト](https://github.com/nor51010/opensource-cobol/wiki/image/pdcurses/vc_run.jpg)

* PDCursesのwin32ディレクトリに移動して、namkeを実行します。
![nmake実行1](https://github.com/nor51010/opensource-cobol/wiki/image/pdcurses/biuld.jpg)
![nmake実行2](https://github.com/nor51010/opensource-cobol/wiki/image/pdcurses/biuld2.jpg)

* 64bit版のビルドをする場合、win32ディレクトリのvcwin32.mak中の/MACHINEをX64に変更します。
![64bit版](https://github.com/nor51010/opensource-cobol/wiki/image/pdcurses/64bit_makfile.jpg)

* nmakeする際には、Visual Stdioの環境設定を64bitで行います。
![vc64bit](https://github.com/nor51010/opensource-cobol/wiki/image/pdcurses/biuld2.jpg)

* 完了すると、DLLファイルができます。
![DLLファイル](https://github.com/nor51010/opensource-cobol/wiki/image/pdcurses/dll.jpg)

* 先ほどのDLLファイルとヘッダーファイルを所定の場所に置きます。D:\osscobol\libにpdcurses.dllを、D:\osscobol\includeにcurses.h、curspriv.hを設置します。
![ヘッダーファイル](https://github.com/nor51010/opensource-cobol/wiki/image/pdcurses/download.jpg)


