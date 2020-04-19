１．ワークフォルダの作成
mkdir work            
cd work   

２．ソースファイルの入手と展開
wget --no-check-certificate https://github.com/CSReviser/CaptureStream/archive/master.tar.gz
tar xpvf master.tar.gz
rm master.tar.gz
cd CaptureStream-master     
※今回はGithubで公開されている派生版のCaptureStreamを前提にしています。
OSDNで公開されているソースファイルは前提にしていません。

３．ビルドする
qmake && make

４．ビルドしたファイルを実行する
./CaptureStream
※ffmpegは別途入手する必要があります。
