[前へ](https://github.com/tanakaedu/milkcocoa-unity/wiki/%E4%BD%9C%E6%A5%AD04-%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E3%82%92Unity%E3%81%AB%E9%80%81%E4%BF%A1%E3%81%99%E3%82%8B) | [次へ](https://github.com/tanakaedu/milkcocoa-unity/wiki/%E4%BD%9C%E6%A5%AD06-%E3%83%97%E3%83%AC%E3%82%A4%E3%83%A4%E3%83%BC%E3%82%92%E6%93%8D%E4%BD%9C%E3%81%A7%E3%81%8D%E3%82%8B%E3%82%88%E3%81%86%E3%81%AB%E3%81%99%E3%82%8B)

# ここでやること
- プレイヤーの情報を、一定時間ごとにMilkcocoaに送信する
- Milkcocoaに届いたデータを、Unityに送る
- Unityで、送られてきたデータから、他プレイヤーの生成、メッセージの設定、座標の記憶を行う

# プレイヤーの情報を、一定時間ごとにMilkcocoaに送信する
## JavaScriptの作業
### Unityから呼び出すMilkcocoaの送信関数sendMyData()を作成する
- main.jsをエディタで開く。
- 以下の関数を追加する。
````javascript
// Unityから呼び出して、文字列をMilkcocoaに送信する関数
function sendMyData(dt) {
  chatDataStore.send(dt);
}
````

### Milkcocoaから届いたデータをUnityのupdateData()に渡す
- 引き続き、main.jsに以下を追加する。
 - 1行目は、Milkcocoaからsendでデータが送られてきた時の処理を設定するためのイベント登録である。
 - 届いたデータはdata.valueに入っているので、UnityにSendMessage()で送信する。
````javascript
// Milkcocoaからsendが届いた時に呼ばれるイベント。UnityのupdateData()関数をdata.valueを渡して呼び出す
chatDataStore.on("send",function(data){
  u.getUnity().SendMessage("CommMilkcocoa","updateData",data.value);
});
````
- 上書き保存する。

## Unityの作業
### 一定時間ごとにJavaScriptのsendMyDataを呼び出す
- CMilkcocoa.csをエディタで開く。
- 送信間隔のミリ秒を設定できるようにするために、以下の変数を5行目付近に定義。
````cs
	public static float SendMilliSec = 100;
````
- 送信用のコルーチンを作成する。コルーチンについては[こちら](http://docs-jp.unity3d.com/Documentation/Manual/Coroutines.html)
````cs
	// 一定時間ごとにMilkcocoaに自分のデータを送信するコルーチン
	IEnumerator SendMilkcocoa() {
		while (true) {
			if (myPlayer != null) {
				CPlayer pl = myPlayer.GetComponent<CPlayer>();
				// 名前,メッセージ,x,y,zの文字列を生成。WWW.EscapeURL()でURLエンコード
				string senddata = WWW.EscapeURL(pl.getPlayerName())
					+","+WWW.EscapeURL(pl.getMessage())
					+","+pl.transform.position.x
					+","+pl.transform.position.y
					+","+pl.transform.position.z;
				// JavaScriptのsendMyData()関数にsenddataを送る
				Application.ExternalCall("sendMyData",senddata);
			}
			// 指定のミリ秒待つ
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
引き続き、CMilkcocoa.csに関数を追加する。差しあたり以下を処理する。
- データをコンマで分割して、名前とメッセージはURLデコードする。
- 同じ名前のオブジェクトを探す。
 - 見つからない場合は、他のプレイヤーとして登録する。
 - 自分と同じ名前の時はこれ以降の処理はしない。
- メッセージを設定する。
````cs
	// JavaScriptから呼び出すsendで他から届いたデータを処理する関数
	public void updateData(string dt) {
		// ,で文字列を分割して、名前とメッセージはURLデコードする
		string [] sepa = {","};
		string [] param = dt.Split(sepa,System.StringSplitOptions.None);
		param [0] = WWW.UnEscapeURL (param [0]);
		param [1] = WWW.UnEscapeURL (param [1]);

		// プレイヤー検索
		GameObject go = getPlayerByName(param[0]);
		// プレイヤーと同一の時は処理しない
		if (go == null) {
				// 追加するので、リストをクリア
				goPlayers = null;

				// 他のプレイヤーとして登録させる
				go = (GameObject)Instantiate (prefPlayer);
				go.SendMessage ("setPlayerName", param [0]);
				goPlayers = GameObject.FindGameObjectsWithTag ("Player");
		} else if (go == myPlayer) {
			// プレイヤーと等しい場合は届いたデータは処理不要
			return;
		}

		// データを設定
		go.SendMessage("setMessage",param[1]);
	}
````
- 上書き保存して、Unityに戻る。
- [File]>[Build & Run]で、リビルドする。

ブラウザを2つ以上起動して、index.htmlを開く。一方で名前を入力して[login]すると、もう一方にもPlayerが登場するようになる。
- もう一方のブラウザから、同じ名前でログインを試みて、エラーが発生することを確認しよう。
- もう一方のブラウザで、違う名前でログインすると、Playerが2つになり、一方のブラウザにも登場するのを確認しよう。
- ブラウザを選択しないと、登場しない場合がある。
- webフォルダを他のPCにコピーしたり、Webサーバーにアップロードして、他のPCでindex.htmlを開いても、同様に連携できる。

以上で、自分と他の人のゲームオブジェクトを表示できるようになった。残りは、プレイヤーの移動、座標の送受信、送られてきたオブジェクトの移動処理である。

[前へ](https://github.com/tanakaedu/milkcocoa-unity/wiki/%E4%BD%9C%E6%A5%AD04-%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E3%82%92Unity%E3%81%AB%E9%80%81%E4%BF%A1%E3%81%99%E3%82%8B) | [次へ](https://github.com/tanakaedu/milkcocoa-unity/wiki/%E4%BD%9C%E6%A5%AD06-%E3%83%97%E3%83%AC%E3%82%A4%E3%83%A4%E3%83%BC%E3%82%92%E6%93%8D%E4%BD%9C%E3%81%A7%E3%81%8D%E3%82%8B%E3%82%88%E3%81%86%E3%81%AB%E3%81%99%E3%82%8B)
