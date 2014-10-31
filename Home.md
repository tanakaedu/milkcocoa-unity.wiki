# 作業メモ
- [公式サイト](https://mlkcca.com/?lang=en)
- 新規作成でユーザー登録
 - メールアドレスとパスワードを登録
 - メールを開いて、認証のリンクをクリック
- 公式サイトに戻って、メールアドレスとパスワードでログイン

# チュートリアル
- [公式のチュートリアル](https://mlkcca.com/tutorial/page1.html)を見て、一通り操作してみる。
- エディタは何でもよいが、保存するときはUTF-8で保存すること。

# チュートリアルのindex.html
````
<!doctype html> <!-- HTML5-->
<html lang="ja"> <!-- 日本語-->
<head> <!-- ヘッダ開始-->
  <meta charset="UTF-8"> <!-- UTF-8-->
  <title>simple chat!</title> <!-- タイトルはsimple chat!-->
  <script src="http://cdn.mlkcca.com/v0.2.7/milkcocoa.js"></script> <!-- milkcocoa本体を読み込み-->
  <script src="main.js"></script> <!-- milkcocoaの呼出スクリプト読み込み-->
</head> <!-- ヘッダ終了-->
<body> <!-- 本文開始-->
  <textarea name="" id="msg" cols="30" rows="4"></textarea> <!-- チャットメッセージの入力場所-->
  <button name="button" onClick="clickEvent()">send message!</button> <!-- クリックされたらclickEvent()を呼び出す-->
  <ul id="board"></ul> <!-- idがboardの結果出力場所-->
</body> <!-- 本文終了-->
</html>
````

# main.js
````
// アプリの設定画面からコピーしてくる
var milkcocoa = new MilkCocoa("https://{your-app-id}.mlkcca.com");/* your-app-id にアプリ作成時に発行される"io-"から始まるapp-idを記入します */
// データストアを生成
var chatDataStore = milkcocoa.dataStore("chat");
var textArea, board;
window.onload = function(){
  textArea = document.getElementById("msg");
  board = document.getElementById("board");
}

// ボタンを押したときに呼ばれる関数。textAreaのデータを読み取って、sendText()を呼び出す
function clickEvent(){
  var text = textArea.value;
  sendText(text);
}

// messageに送りたい文字列を設定して、pushを呼び出す。
// 処理後は、送信完了！と表示して、textAreaを空にする
function sendText(text){
  chatDataStore.push({message : text},function(data){
    console.log("送信完了!");
    textArea.value = "";
  });
}

// データが送られてきた時のコールバック。表示エリアに結果を追加する
chatDataStore.on("push",function(data){
  addText(data.value.message);
});

function addText(text){
  var msgDom = document.createElement("li");
  msgDom.innerHTML = text;
  board.insertBefore(msgDom, board.firstChild);
}
````

# Unityからどうやって使うか
- javascript部分はそのまま動かないだろうから、Webブラウザとの連携が必要だろう
- [こちら](http://docs.unity3d.com/Manual/UnityWebPlayerandbrowsercommunication.html)をみると、BrowserとUnityのWeb Playerで連携ができそう。
- Web Player以外で動かしたい場合は、データの受け渡し用のWebページを作成して、そのページにUnityからアクセスする方法もあるかも。


# 利用するメリット・デメリット
- Web Playerでよい場合は簡単そう。
- Unity自身も通信のコンポーネントは持っているので、あえてmilkcocoaを利用するメリットがあるかは考える必要あり。


# その他メモ
- フリープランでは同時接続数は20まで(2014/10/31現在)


