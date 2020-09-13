ここでは hls版のビルド手順を説明しています。通常版のビルド手順は[こちら](https://github.com/CSReviser/CaptureStream/wiki/ubuntuビルド手順 )をご確認ください。            
UbuntuはOSやqtの組み合わせで環境が様々あり、OSが32bit/64bit版、qtがqt4、qt5など環境に合わせたバイナリでないと動作しない可能性があります。           
ここでは環境に合うように、ご自身でビルドして頂く手順を示します。リリースバイナリが動作しない場合にお試しください。        
[ubuntu qt5インストール手順](https://github.com/CSReviser/CaptureStream/wiki/ubuntu-qt5-インストール手順)も参照ください。

端末から以下の手順でコマンドを実行します。            


０．wgetとffmpegのインストール(初回のみ)         
***
sudo apt install wget ffmpeg
***

１．ワークフォルダの作成       
***
mkdir work                        
cd work              
***

２．ソースファイル(hls版)の入手と展開         
***
wget --no-check-certificate https://github.com/CSReviser/CaptureStream-hls/archive/master.tar.gz              
tar xpvf master.tar.gz        
rm master.tar.gz           
cd CaptureStream-hls-master                   
***

３．ビルドする            
***
qmake && make                
***

４．ffmpegをコピーする            
***
cp /usr/bin/ffmpeg ./                         
***
                        
５．ビルドしたファイルを実行する                                                    
***
./CaptureStream            
***
※ffmpegは実行するCaptureStreamと同じフォルダに置く必要があります。
