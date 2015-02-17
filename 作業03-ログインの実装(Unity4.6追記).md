[前へ](https://github.com/tanakaedu/milkcocoa-unity/wiki/%E4%BD%9C%E6%A5%AD02-JavaScript%E3%81%8B%E3%82%89Unity%E3%81%AE%E9%96%A2%E6%95%B0%E3%82%92%E5%91%BC%E3%81%B3%E5%87%BA%E3%81%99%E3%83%86%E3%82%B9%E3%83%88%28Unity4.6%E8%BF%BD%E8%A8%98%29) | [次へ](https://github.com/tanakaedu/milkcocoa-unity/wiki/%E4%BD%9C%E6%A5%AD04-%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E3%82%92Unity%E3%81%AB%E9%80%81%E4%BF%A1%E3%81%99%E3%82%8B)

# ここでやること
- Playerオブジェクトに、名前とメッセージを管理する機能を付ける。
- 同じ名前のPlayerがいる場合は、エラーを返すようにする。
- PlayerプレハブからPlayerを生成して、名前を設定、成功を返す。


# プレイヤーにパラメータを持たせる
## Unityの作業
### CPlayer.csの作成
- [Project]ビューから[Create]>[C# Script]でスクリプトを作成して、名前を「CPlayer」などにする。
- 作成した[CPlayer]を、[Player]オブジェクトにドラッグ＆ドロップする。
- CPlayerスクリプトをダブルクリックしてエディタで開き、以下のようなプログラムを入力する。
````cs
using UnityEngine;
using System.Collections;
// using UnityEngine.UI;// Unity4.6用

public class CPlayer : MonoBehaviour {
	// 名前の3D Textを記録
	TextMesh textName = null;
	// メッセージの3D Textを記録
	TextMesh textMes = null;

	/* Unity4.6は以下
	// 名前の3D Textを記録
	Text textName = null;
	// メッセージの3D Textを記録
	Text textMes = null;
	*/

	// Use this for initialization
	void Start () {
	
	}
	
	// Update is called once per frame
	void Update () {
	
	}

	// プレイヤー名を返す
	public string getPlayerName() {
		if (textName != null) {
			return textName.text;
		}
		return "";
	}

	// プレイヤー名を設定する
	public void setPlayerName(string nm) {
		// インスタンスを取得していない時は、取得する
		if (textName == null) {
			TextMesh[] txts = gameObject.GetComponentsInChildren<TextMesh> ();
			// 【Unity4.6】Text [] txts = gameObject.GetComponentsInChildren<Text> ();

			foreach (TextMesh txt in txts) {
			// 【Unity4.6】foreach (Text txt in txts) {
				if (txt.name.CompareTo("Name")==0) {
					textName = txt;
				}
				else if (txt.name.CompareTo("Mes") == 0) {
					textMes = txt;
				}
			}
		}
		// データを設定する
		textName.text = nm;
	}

	// メッセージを返す
	public string getMessage() {
		return textMes.text;
	}

	// メッセージを設定する
	public void setMessage(string mes) {
		textMes.text = mes;
	}
}
````
- 上書き保存する。


### ログイン処理を実装
- CMilkcocoa.csをエディタで開く。
- 登録されているプレイヤーから、指定の名前のものを選択する関数を用意する。
````cs
	// Playerタグを持ったゲームオブジェクト
	GameObject [] goPlayers = null;

	// 指定の名前のゲームオブジェクトを返す。見つからない時はnullを返す
	GameObject getPlayerByName(string nm) {
		if (goPlayers == null) {
			goPlayers = GameObject.FindGameObjectsWithTag ("Player");
		}
		foreach (GameObject go in goPlayers) {
			if (go.GetComponent<CPlayer>().getPlayerName().CompareTo(nm) == 0) {
				return go;
			}
		}
		return null;
	}
````
- public void login()関数を以下のように変更する。自分のインスタンスを記録しておくmyPlayerも用意しておく。
````cs
	// プレイヤーのプレハブ
	public GameObject prefPlayer = null;

	// 自分のインスタンス
	private GameObject myPlayer = null;

	// ログイン処理
	public void login(string nm) {
			// 同じ名前のプレイヤーを探す
			if (getPlayerByName (nm) != null) {
					// 同じ名前のプレイヤーがいるので、JavaScriptのエラー関数を呼び出す
					Application.ExternalCall ("login_error", "");
					return;
			}

			// 新しいオブジェクトが追加されたので、次回のプレイヤー検索ではリストを更新する
			goPlayers = null;
			// 登録
			myPlayer = (GameObject)Instantiate (prefPlayer);
			myPlayer.SendMessage ("setPlayerName", nm);
			myPlayer.SendMessage ("setMessage", "");
			Application.ExternalCall ("login_ok");
	}
````
- 上書き保存。
- Unityに戻り、[Hierarchy]ビューの[Player]を、[Project]ビューにドラッグ＆ドロップして、プレハブ化する。
- [Hierarchy]ビューの[Player]を削除する。
- [CommMilkcocoa]を選択して、[Project]ビューの[Player]プレハブをドラッグして、[Inspector]ビューの[Pref Player]欄にドロップする。
- [File]>[Build & Run]でリビルドする。

以上で、Unityの準備完了。引き続き、JavaScriptに機能を追加する。


# JavaScriptの作業
- main.jsを開く
- 一番下に、Unityから呼び出すための以下の関数を追加する。
````javascript
// 成功。特にやることはないので空
function login_ok() {
}

// エラー
function login_error() {
  isLogin = false;
  document.getElementById("btn").textContent = "login";
  alert("同じ名前のユーザーがすでにいます。");
}
````
- 上書き保存をして、index.htmlを更新する。

名前に適当な文字を入力して、loginボタンを押してみよう。成功していれば、Unityの画面に球が表示されて、名前が入力したものになる。

まだMilkcocoaの機能を利用していないので、ブラウザを複数開いて、同じ名前でログインを試みても、ログインが可能で、他のブラウザに登場することもない。もうしばらく、他の機能を実装したのち、通信を実装していく。

[前へ](https://github.com/tanakaedu/milkcocoa-unity/wiki/%E4%BD%9C%E6%A5%AD02-JavaScript%E3%81%8B%E3%82%89Unity%E3%81%AE%E9%96%A2%E6%95%B0%E3%82%92%E5%91%BC%E3%81%B3%E5%87%BA%E3%81%99%E3%83%86%E3%82%B9%E3%83%88%28Unity4.6%E8%BF%BD%E8%A8%98%29) | [次へ](https://github.com/tanakaedu/milkcocoa-unity/wiki/%E4%BD%9C%E6%A5%AD04-%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E3%82%92Unity%E3%81%AB%E9%80%81%E4%BF%A1%E3%81%99%E3%82%8B)
