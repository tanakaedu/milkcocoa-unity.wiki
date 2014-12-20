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

