[前へ](https://github.com/tanakaedu/milkcocoa-unity/wiki/%E4%BD%9C%E6%A5%AD03-%E3%83%AD%E3%82%B0%E3%82%A4%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A3%85%28Unity4.6%E8%BF%BD%E8%A8%98%29) | [次へ](https://github.com/tanakaedu/milkcocoa-unity/wiki/%E4%BD%9C%E6%A5%AD05-%E3%83%97%E3%83%AC%E3%82%A4%E3%83%A4%E3%83%BC%E3%81%AE%E6%83%85%E5%A0%B1%E3%82%92milkcocoa%E3%81%AB%E9%80%81%E4%BF%A1%E3%81%99%E3%82%8B)

# ここでやること
- [send messege]を押すと、Unityにメッセージを設定できるようにする。

# Unityの作業
- JavaScriptからメッセージを受け取る関数setMessage()を用意する。
- CMilkcocoa.csをエディタで開く。
- 以下の関数を追加する。
````cs
	// JavaScriptから呼び出す関数
	public void setMessage(string mes) {
		if (myPlayer != null) {
			myPlayer.SendMessage("setMessage",mes);
		}
	}
````
- 上書き保存をして、Unityに戻る。
- [File]>[Build & Run]で、リビルドする。


# JavaScriptの作業
[send message]ボタンにUnityへのデータの送信機能を追加する。
- main.jsをエディタで開く。
- clickEvent()関数を探し、以下のように変更する。
````javascript
function clickEvent(){
  if (!isLogin) {
    isLogin = true;
    document.getElementById("btn").textContent = "send message!";
    // Unity
    u.getUnity().SendMessage("CommMilkcocoa","login",textName.value);
  }
  u.getUnity().SendMessage("CommMilkcocoa","setMessage",textArea.value);
}
````
- 上書き保存する。
- index.htmlを開いて、再読み込みをする。
- 名前をメッセージを設定して、loginを押す。

以上で、メッセージをUnityに送信することができるようになった。ログイン後、メッセージ内容を変更して[send message]ボタンを押すと、Unityのメッセージが変更されることも確認しよう。

# おまけ
- JavaScriptのイベントを調べて、textareaの内容が変更したら、すぐにUnityのsendMessage()を呼び出すようにすれば、[send message]ボタンがなくてもすぐに変更を反映することができるようになる。余力のある人は調べて試してみよう。

[前へ](https://github.com/tanakaedu/milkcocoa-unity/wiki/%E4%BD%9C%E6%A5%AD03-%E3%83%AD%E3%82%B0%E3%82%A4%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A3%85%28Unity4.6%E8%BF%BD%E8%A8%98%29) | [次へ](https://github.com/tanakaedu/milkcocoa-unity/wiki/%E4%BD%9C%E6%A5%AD05-%E3%83%97%E3%83%AC%E3%82%A4%E3%83%A4%E3%83%BC%E3%81%AE%E6%83%85%E5%A0%B1%E3%82%92milkcocoa%E3%81%AB%E9%80%81%E4%BF%A1%E3%81%99%E3%82%8B)
