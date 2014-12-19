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
	IEnumerator SendMilkcocoa() {
		while (true) {
			if (myPlayer != null) {
				CPlayer pl = myPlayer.GetComponent<CPlayer>();
				string senddata = WWW.EscapeURL(pl.getPlayerName())
					+","+WWW.EscapeURL(pl.getMessage())
					+","+pl.transform.position.x
					+","+pl.transform.position.y
					+","+pl.transform.position.z;
				Application.ExternalCall("sendMyData",senddata);
			}
			yield return new WaitForSeconds(SendMilliSec/1000.0f);
		}
	}
````
- void Start()関数で、コルーチンを呼び出す。
````cs
	// Use this for initialization
	void Start () {
		StartCoroutine("SendMilkcocoa");
	}
````

### データの受信関数を作成
CMilkcocoa.csに、以下の関数を追加する。差しあたり以下を処理する。
- データをURLデコードして、コンマ分割する。
- 自分と同じ名前の時は処理を無視
- Playerタグで同じ名前のオブジェクトを探す。
 - ない場合は、新しいオブジェクトの作成
 - ある場合は、メッセージを設定する
````cs
	public void updateData(string dt) {
		string [] sepa = {","};
		string [] param = dt.Split(sepa,System.StringSplitOptions.None);
		param [0] = WWW.UnEscapeURL (param [0]);
		param [1] = WWW.UnEscapeURL (param [1]);

		// プレイヤーと同一の時は処理しない
		if (	(myPlayer != null)
		&&	(myPlayer.GetComponent<CPlayer> ().getPlayerName ().CompareTo (param [0]) == 0)) {
			return;
		}

		GameObject go = getPlayerByName(param[0]);
		if (go == null) {
			// 他のプレイヤーとして登録させる
			go = (GameObject)Instantiate(prefPlayer);
			go.SendMessage("setPlayerName",param[0]);
			goPlayers = GameObject.FindGameObjectsWithTag ("Player");
		}
		// データを設定
		go.SendMessage("setMessage",param[1]);
	}
````

以上で、複数のブラウザから違う名前でログインすると、自分と他の人のゲームオブジェクトを表示できるようになった。最後、プレイヤーの移動と、座標の送受信、送られてきたオブジェクトの移動処理を実装すればひとまず完成となる。

