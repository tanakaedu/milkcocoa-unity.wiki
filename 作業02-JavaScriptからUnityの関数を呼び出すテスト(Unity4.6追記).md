[前へ](https://github.com/tanakaedu/milkcocoa-unity/wiki/%E4%BD%9C%E6%A5%AD01-Unity%E3%81%AEWeb%E3%83%9A%E3%83%BC%E3%82%B8%E3%82%92%E4%BD%9C%E6%88%90%E3%81%97%E3%81%A6%E3%80%81Milkcocoa%E3%81%AE%E3%83%81%E3%83%A5%E3%83%BC%E3%83%88%E3%83%AA%E3%82%A2%E3%83%AB%E3%82%92%E8%BF%BD%E5%8A%A0%28Unity4.6%E8%BF%BD%E8%A8%98%29) | [次へ](https://github.com/tanakaedu/milkcocoa-unity/wiki/%E4%BD%9C%E6%A5%AD03-%E3%83%AD%E3%82%B0%E3%82%A4%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A3%85%28Unity4.6%E8%BF%BD%E8%A8%98%29)

# ここでやること
- Unity
 - ログイン情報を受け取って、JavaScriptから送られてきた文字列を表示する。
- JavaScript
 - 必要なインターフェースや変数を追加(名前の入力欄と、send message!をloginに変更)。
 - loginを押すと、Unityで作成したログイン関数を呼び出すようにする。


# Unityでの作業

## Milkcocoaから呼び出すスクリプトを作成
JavaScriptからUnityの関数が呼び出せるかを試すため、まずは受け取った名前をプレイヤーのName欄に表示させる。

- [GameObject]>[Create Empty]で空のゲームオブジェクトを作成して、「CommMilkcocoa」などの名前にする。
- [Project]ビューから[Create]>[C# Script]を選択して新規スクリプトを作成し、「CMilkcocoa」などの名前にする。
- 作成した[CMilkcocoa]をドラッグして、[Hierarchy]ビューの[CommMilkcocoa]にドロップする。
- [CMilkcocoa]をダブルクリックして、コードエディタを開く。
- JavaScriptから呼び出すログイン用関数login()を追加する。仮実装として、送られてきた名前を現在表示されているPlayerのNameに表示する。

Unity4.5以前はこちら
```cs
	// ログイン処理(Unity4.5版)
	public void login(string nm) {
		GameObject go = GameObject.FindGameObjectWithTag ("Player");
		TextMesh[] tex = go.GetComponentsInChildren<TextMesh> ();
		foreach (TextMesh t in tex) {
			if (t.name.CompareTo("Name") == 0) {
				t.text = nm;
			}
		}
	}
```

Unity4.6はこちら
```cs
	// ログイン処理(Unity4.6)
	public void login(string nm) {
		GameObject go = GameObject.FindGameObjectWithTag ("Player");
		Text [] tex = go.GetComponentsInChildren<Text> ();
		foreach (Text t in tex) {
			if (t.name.CompareTo("Name") == 0) {
				t.text = nm;
			}
		}
	}
```
- 【Unity4.6】Textでエラーが出るので、Textを右クリック>[Resolve]>[using UnityEngine.UI;]を選択。
- 上書き保存する。
- Unityに戻り、エラーが発生していたら修正する。
- [File]>[Build & Run]を選択して、実行ファイルを更新する。
- ブラウザ上で起動したらここまでOK。

Unity側の受け入れ準備はこれで完了。main.jsに、送信側を作成する。


# JavaScriptでの作業
## 名前の入力欄を追加して、ボタンの表示を変更する
- webフォルダ内のindex.htmlをVisual Studioなどで開く。
- 136行目付近に、textareaのタグがあるので、その上に以下のタグを追加して、名前の入力欄を作成する。
```html
        <input type="text" name="" id="nm" maxlength="16" />
```
- 2行下にbuttonタグがあるので、以下のように修正。btnというIDで指定できるようにして、表示をlogin!に変更する。
```html
        <button name="button" id="btn" onClick="clickEvent()">login!</button>
```
- 上書き保存する。

## JavaScriptからUnityの呼び出し
### WebPageからUnityの呼び出し方
[Unity公式ページ](http://docs.unity3d.com/Manual/UnityWebPlayerandbrowsercommunication.html)より
- GameObject.SendMessage関数と同じように呼び出すことができる。
- WebPageからは、オブジェクト名、関数名、一つの引数の3つを指定して呼び出す。
- initPlugin()でUnityにアクセスするためのオブジェクトを初期化して、getUnity().SendMessage(ゲームオブジェクト名,関数名",引数の文字列)で呼び出す。

### 作業手順
- main.jsをVisual Studioなどで開く。
- 4行目を以下のように修正して、名前欄とログイン済みかのフラグを記録する変数を定義する。
```javascript
var textArea, board, textName, isLogin;
```
- すぐ下のwindow.onloadを以下のように修正。名前欄をtextNameでアクセスできるようにして、ログインフラグを下す。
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

  var text = textArea.value;
  sendText(text);
}
```
- 上書き保存をする。
- UnityのWebフォルダ内のindex.htmlを起動する。起動済みの場合は再読み込み。
- 名前欄に文字を入力して、[login]ボタンを押したら、Unityの名前が変更されるのを確認する。
- メッセージはまだUnityに渡していないので、ブラウザに追加されるのみ。

以上で、JavaScriptからUnityの呼び出し方法が確認できた。
次は、ログインの実際の動作を実装する。

[前へ](https://github.com/tanakaedu/milkcocoa-unity/wiki/%E4%BD%9C%E6%A5%AD01-Unity%E3%81%AEWeb%E3%83%9A%E3%83%BC%E3%82%B8%E3%82%92%E4%BD%9C%E6%88%90%E3%81%97%E3%81%A6%E3%80%81Milkcocoa%E3%81%AE%E3%83%81%E3%83%A5%E3%83%BC%E3%83%88%E3%83%AA%E3%82%A2%E3%83%AB%E3%82%92%E8%BF%BD%E5%8A%A0%28Unity4.6%E8%BF%BD%E8%A8%98%29) | [次へ](https://github.com/tanakaedu/milkcocoa-unity/wiki/%E4%BD%9C%E6%A5%AD03-%E3%83%AD%E3%82%B0%E3%82%A4%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A3%85%28Unity4.6%E8%BF%BD%E8%A8%98%29)
