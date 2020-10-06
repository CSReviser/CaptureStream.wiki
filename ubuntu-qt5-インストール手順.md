Ubuntuにqt5をインストールする手順です。                       
Ubuntu標準のqt4の環境では動作しないかもしれませんので、qt5のライブラリをインストールする手順の紹介です。             
※最新のubuntu20.04以降ではqt5が標準になっているようです。            

端末から以下のコマンドを実行します。          
***
sudo apt update && sudo apt upgrade -y         
***
上記は一行のコマンドです。
終了したら以下のコマンドを実行してください。          
***
sudo apt install qtbase5-dev qttools5-dev-tools qt5-default qtscript5-dev        
***
上記は一行のコマンドです。         
※もしかしたら不足のモジュールを追加してインストールが必要かもしれません。
