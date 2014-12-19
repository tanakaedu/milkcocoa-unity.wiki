# ここでやること
- Milkcocoaからsend messegeを押すことで、Unityにメッセージを設定できるようにする。

# Unityの作業
- 自分自身を見分けるために、自分のプレイヤーをCMilkcocoaに記録しておくようにする。
- CMilkcocoa.csをエディタで開く。
- 6行目付近に以下を追加する。
````cs
	private GameObject myPlayer = null;
````
- ログイン処理(public void login())内のgoを、myPlayerに変更する。変更後は以下の通り。


- メッセージを受け取る関数setMessage()を、


