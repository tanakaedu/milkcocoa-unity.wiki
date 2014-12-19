# ここでやること
- Milkcocoaからsend messegeを押すことで、Unityにメッセージを設定できるようにする。

# Unityの作業
- メッセージを受け取る関数setMessage()を用意する。
- CMilkcocoa.csをエディタで開く。
- 以下の関数を追加する。
````cs
	void setMessage(string mes) {
		if (myPlayer != null) {
			myPlayer.SendMessage("setMessage",mes);
		}
	}
````

# JavaScriptの作業
- send messageボタンにUnityへのデータの送信機能を追加する。
- main.jsをエディタで開く。
- 以下のように変更する。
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

