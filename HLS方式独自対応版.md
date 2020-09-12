オリジナルのCaptureStreamはHLS方式に対応した当初は、HLS方式に独自に対応し、ファイルのダウンロードにffmpegを使用していませんでした。ffｍpegはファイル形式の変換のみに使用されていました。その後、HLS方式独自対応をやめ、ffmpegを使う対応に変更しましたが、一部に環境依存などでffmpegを使うダウンロードが上手く動作しない報告があがり、一時期は旧版のHLS方式独自対応版が最新版と共に公開されていました。                       
CaptureStreamの公開終了と共にHLS方式独自対応版の公開も終了し、今は入手できませんが、残されたソースコードを元にCaptureStream-hls版（HLS方式独自対応版）を作ってみました。　　                               
[CaptureStrea-hls（HLS方式独自対応版）](https://github.com/CSReviser/CaptureStream-hls/blob/master/README.md/)                       

ファイルのダウンロードにffmpegを使用していないのでffmpegｄのHLS方式ダウンロードが上手く動作しない環境でも動作する可能性があります。               
但し、openssl.exe(Windowsの場合)の準備が別途必要です。                                　　　　　　　　