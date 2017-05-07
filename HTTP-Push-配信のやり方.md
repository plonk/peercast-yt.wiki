１．設定ページでブロードキャストの許可設定をチェックします。

![image](https://cloud.githubusercontent.com/assets/1680210/25037573/d3ce0f4c-2134-11e7-8b4a-037203b17b94.png)

２．外部のホストがエンコードする場合は、フィルターの設定でホストの IP がプライベートになるようにしてください。

３．配信フォームの上部にある「HTTP Push ストリーム」から URL 作成用のフォームに行きます。

４．チャンネル名などを入力すると URL が作成されるので、この URL を ffmpeg のコマンドラインに指定して、エンコードを開始してください。

![image](https://cloud.githubusercontent.com/assets/1680210/25067651/d40832ac-2284-11e7-9cc0-e8cf07ac1ef5.png)

例：

    ffmpeg -re -rtbufsize 100MB -flags +global_header -framerate 30 -video_size 640x360 -f dshow -i video="SCFF DirectShow Filter":audio="ライン入力 (BEHRINGER USB WDM AUDIO " -threads 0 -vcodec libx265 -tune ssim -preset ultrafast -b 900k -af aresample=async=1 -acodec libvo_aacenc -ar 44100 -ab 96k -ac 2 -vol 256 -f matroska "http://127.0.0.1:7144/?name=予定地&genre=spGame&desc=アスカ+盾縛り&url=http://example.com"

上手く行けばチャンネルが作成されます。なお、ビットレートは自動計測です。

![](https://pbs.twimg.com/media/C9W5TGuUMAIOuez.jpg)
