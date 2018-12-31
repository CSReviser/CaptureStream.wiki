# **CaptureStream** 
Welcome to the CaptureStream wiki!
***
## **[概要](https://github.com/CSReviser/CaptureStream/wiki/%E6%A6%82%E8%A6%81)**

***
## **[使い方](https://github.com/CSReviser/CaptureStream/wiki/%E4%BD%BF%E3%81%84%E6%96%B9)**

### Qt版（GUI版）
・ダウンロードしたファイルを展開し、語学講座ダウンローダフォルダの中にあるCaptureStream.exe(Windows)または CaptureStream(Linux)を実行してください。ダウンロードしたい講座名にチェックし、ダウンロードボタンをクリックします。


・タスクスケジューラやcrontabで自動ダウンロードする場合は、引数として「-nogui」を渡してください。CaptureStream.iniの設定に従ってダウンロードを実行します。CaptureStream.iniの設定には通常通りアプリをGUIで起動し、必要な講座にチェックしたあと、プログラムを終了します。

・新しいバージョンのアプリを使用してうまく動作しない場合、プログラムを終了し、プログラムと同じフォルダにある設定ファイル (CaptureStream.ini)を捨ててから再度、起動してください。Windowsで拡張子を表示する設定にしていない場合、フォルダの中の２つのCaptureStreamのうちサイズの小さいファイルを削除してください。

***
# **システム要件**
システム: Linux(Ubuntuなど), Windows

高解像度ディスプレイ表示には非対応

MacOSXは環境がないのでバイナリ作成、評価ができません。オリジナルツールの開発環境はMacなそうなのでバイナリをビルドすれば動作する可能性はあります。

ファイル自体のダウンロードにはffmpegを利用します。ダウンロードに失敗する場合は ffmpegのバージョンを変更(アプリフォルダ内のffmpegを入替)することにより改善される場合があります。



***
# **ダウンロード**
[ダウンロード（releases）](https://github.com/CSReviser/CaptureStream/releases)

使用するOSにあったファイルをダウンロードしてください。

***
# 最新リリース
## 安定版(master)
[2018/12/27版](https://github.com/CSReviser/CaptureStream/releases/tag/20181227)
講座ボタンを３個追加。基礎英語０、おもてなしの中国語、おもてなしのハングル講座を独立したボタンに設定。ボキャブライダーは非対応です。
### Windows版:32ビット
CaptureStream-Windows-20181227.zip

### Ubuntu版:64ビット
CaptureStream-Ubuntu-20181227.zip
***
## テスト／試行版(test)
[2018/12/29版](https://github.com/CSReviser/CaptureStream/releases/tag/20181229)
ボキャブライダー対応の試行版。
### Windows版:32ビット
CaptureStream-Windows-20181229.zip

### Ubuntu版:64ビット
CaptureStream-Ubuntu-20181229.zip


***
# 制限事項
・CaptureStreamは高解像度ディスプレイ表示には非対応です。
オリジナルツールのticketにダウンロードボタンが表示されない問題、高解像度、DPIなどのキーワードで報告されている問題です。プログラムを根本的に修正する必要がある為、対応できません。
[CaptureStream Ticket](https://osdn.net/projects/capturestream/ticket/)

・欧州系のまいにちXXX語は、１つのボタンに入門（初級）と応用（中級）を割り当てています。講座ボタンを追加すること自体は可能ですが、ボタンを増やすとオリジナルGUIを損なうので、最低限に留めたい考えです。