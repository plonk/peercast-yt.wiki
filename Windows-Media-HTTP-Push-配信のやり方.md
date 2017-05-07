Windows Media エンコーダーなどから Push 方式で配信をする方法です。ポートの開かない環境からリモートの PeerCast サーバーに配信することができます。

（PeerCastの設定で、ポートでのブロードキャストが許可されていて、また、エンコーダーを動かすホストのネットワークがプライベートとして登録されている必要があります。）

1. リレーページで配信ボタンを押して配信ページへ行きます。

2. 下の方にある「Windows Media HTTP Push ストリーム」フォームで、チャンネル名などの項目を入力すると、「サーバー名」「公開ポイント」と「URL」が作成されます。

![image](https://cloud.githubusercontent.com/assets/1680210/25239940/817ed832-262c-11e7-84d8-96d80bac807d.png)

3. WME を使う場合は、セッションのプロパティでサーバー名と公開ポイントにそれぞれ作成された値を貼り付けてください。Expression Encoder を使う場合は「出力タブ→パブリッシュポイント→場所」に作成されたURLを貼り付けてください。

![image](https://cloud.githubusercontent.com/assets/1680210/25239989/a981063e-262c-11e7-9441-bf71d40ca610.png)

![image](https://cloud.githubusercontent.com/assets/1680210/25239994/acc2d304-262c-11e7-8a1a-8b617c1fbe4b.png)

4. エンコーダーの開始ボタンを押すとチャンネルが作成されて配信が開始します。