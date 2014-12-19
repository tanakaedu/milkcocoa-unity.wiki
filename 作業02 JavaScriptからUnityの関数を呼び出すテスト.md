# ここでやること
- Unity
 - ログイン情報を受け取って、画面に自分用のPlayerプレハブを出現させる関数を実装
- JavaScript
 - 必要なインターフェースや変数を追加(名前の入力欄と、send message!をloginに変更)
 - loginを押すと、Unityで作成したログイン関数を呼び出すようにする


# Unityでの作業

## Milkcocoaと連携するためのスクリプトを作成
- [Project]の[Create]>[C# Script]を選択して新規スクリプトを作成し、「CMilkcocoa」などの名前にする。
- [GameObject]>[Create Empty]で空のゲームオブジェクトを作成して、「CommMilkcocoa」などの名前にする。
- [Project]に作成した[CMilkcocoa]をドラッグして、[Hierarchy]に作成した[CommMilkcocoa]にドロップする。


## JavaScriptとの通信を試す
JavaScript側から渡されるデータの形式などを確認するため、まずは受け取った引数をLogで表示する機能を実装する。

- [CMilkcocoa]をダブルクリックして、コードエディタを開く。
- 生成するPlayerのプレハブを保持するために、5行目に以下を追加する。
```cs
	public GameObject prefPlayer;
```
- JavaScriptから呼び出すログイン用関数login()を6行目から追加する。さしあたり、呼び出しに成功したらプレイヤーを生成して、名前に受け取ったデータを表示するようにする。
```cs
	public void login(string nm) {
		GameObject go = (GameObject)GameObject.Instantiate(prefPlayer);
		TextMesh[] tex = go.GetComponentsInChildren<TextMesh> ();
		foreach (TextMesh t in tex) {
			if (t.name.CompareTo("Name") == 0) {
				t.text = nm;
			}
		}
	}
```
- 上書き保存する。
- Unityに戻り、エラーが発生していたら修正する。
- [Hierarchy]から[CommMilkcocoa]を選択する。
- [Inspector]の[CMilkcocoa(Script)]の欄に、[Pref Player]が追加されるので、[Project]の[Player]をドラッグ＆ドロップする。
- [File]>[Build & Run]を選択する。
- 実行できたらここまでOK。


# JavaScriptでの作業
## 名前の入力欄を追加して、ボタンの表示を変更する
- Unityのプロジェクトフォルダを開き([Project]の適当なアセットを右クリック>[Show in explorer]を選択)、index.htmlを保存したフォルダを開いて、index.htmlをVisual Studioなどで開く。
- 136行目付近に、textareaのタグがあるので、その上に以下のタグを追加する。
```html
        <input type="text" name="" id="nm" maxlength="16" />
```
- 2行下にbuttonタグがあるので、以下のようにメッセージを修正する。
```html
        <button name="button" id="btn" onClick="clickEvent()">login!</button>
```
- 上書き保存する。

## Unityを呼び出す
### WebPageからUnityの呼び出し方
[Unity公式ページ](http://docs.unity3d.com/Manual/UnityWebPlayerandbrowsercommunication.html)より
- GameObject.SendMessage関数と同じように呼び出すことができる。
- WebPageからは、オブジェクト名、関数名、一つの引数の3つを指定して呼び出す。
- initPlugin()でUnityにアクセスするためのオブジェクトを初期化して、getUnity().SendMessage(ゲームオブジェクト名,関数名",引数の文字列)で呼び出す。


### 作業手順
- main.jsをVisual Studioなどで開く。
- 4行目を以下のように修正する。
```javascript
var textArea, board, textName, isLogin;
```
- すぐ下のwindow.onloadを以下のように修正。名前欄をtextNameでアクセスできるようにして、ログインフラグを下している。
```javascript
window.onload = function(){
  textArea = document.getElementById("msg");
  board = document.getElementById("board");
  textName = document.getElementById("nm");
  isLogin = false;
}
```
- ボタンの処理を行う**clickEvent()**を以下のように修正。
```javascript
function clickEvent(){
  if (!isLogin) {
    isLogin = true;
    document.getElementById("btn").textContent = "send message!";
    // Unityのloginを呼び出す
    u.getUnity().SendMessage("CommMilkcocoa","login",textName.value);
  }
}
```
- 上書き保存をする。
- UnityのWebページに保存していたindex.htmlを呼び出して再読み込み
- 名前の欄に何か文字を入力して、loginボタンを押したら、Unityに球が表示され、名前が変更されているのを確認する。


