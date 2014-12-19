# ここでやること
- プレイヤーの情報を、一定時間ごとにmilkcocoaに送信する
- milkcocoaに届いたデータを、Unityに送る
- Unityで、送られてきたデータから、他プレイヤーの生成、メッセージの設定、座標の記憶を行う

# プレイヤーの情報を、一定時間ごとにmilkcocoaに送信する
## JavaScriptの作業
### Unityから呼び出すmilkcocoaの送信関数sendMyData()を作成する
- main.jsをエディタで開く。
- 以下の関数を追加する。
````javascript
function sendMyData(dt) {
  chatDataStore.send(dt);
}
````

### milkcocoaから届いたデータをUnityのupdateData()に渡す
- main.jsに以下を追加する。
 - 1行目は、milkcocoaからsendでデータが送られてきた時の処理を設定するためのイベント登録である。
 - 届いたデータはdata.valueに入っているので、UnityにSendMessage()で送信する。
````javascript
chatDataStore.on("send",function(data){
  u.getUnity().SendMessage("CommMilkcocoa","updateData",data.value);
});
````
- 上書き保存する。

## Unityの作業
### 一定時間ごとにJavaScriptのsendMyDataを呼び出す
- CMilkcocoa.csをエディタで開く。
- 送信間隔のミリ秒を設定できるようにするために、以下の変数を6行目付近に定義。
````cs
	public float SendMilliSec = 100;
````
- 送信用のコルーチンを作成する。コルーチンについては[こちら](http://docs-jp.unity3d.com/Documentation/Manual/Coroutines.html)
````cs

````




