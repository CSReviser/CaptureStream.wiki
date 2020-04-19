Ubuntuの2020年度版リリースバイナリは64ビット版qt5でビルドしています。           
32bit版OS、qt4環境の方はご自身でビルドして頂ければ動作するかもしれません。        
[ubuntu qt5インストール手順](https://github.com/CSReviser/CaptureStream/wiki/ubuntu-qt5-インストール手順)も参照ください。

端末から以下の手順でコマンドを実行します。            


１．ワークフォルダの作成       
***
mkdir work                        
cd work              
***

２．ソースファイルの入手と展開         
***
wget --no-check-certificate https://github.com/CSReviser/CaptureStream/archive/master.tar.gz              
tar xpvf master.tar.gz        
rm master.tar.gz           
cd CaptureStream-master                   
***

３．ビルドする            
***
qmake && make                
***

４．ビルドしたファイルを実行する                          
***
./CaptureStream            
***
※ffmpegは別途入手する必要があります。
