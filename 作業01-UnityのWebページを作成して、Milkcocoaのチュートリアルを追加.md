# 目指すもの
- Milkcocoaの通信を使って、以下を行う
 - milkcocoaのIDでユーザー特定
 - 名前とメッセージをUnityのオブジェクトの下に表示
 - 矢印キーでUnityのオブジェクトを操作

# 通信するオブジェクト
- nm:ユーザー名(ユニークであること)
- msg:メッセージ
- velx:X速度
- vely:y速度

# 作業予定
- ログイン機能
 - Unity側：spawnPlayer(id)を作成し、指定のIDを持ったプレイヤーをInstanciate()する
 - JavaScript側：buttonを押したら実行
 - getCurrentUser(callback)で、idを取得
 - idを指定して、UnityのspawnPlayer(id)を呼び出す

- 

# 作業手順
## Unityで基本的な状態を作成
- Unityで新規プロジェクトを作成
- Cubeで画面の外に枠を作る
- プレイヤー代わりのSphereを作成し、Playerとい名前にする
- Playerの子供に2つ3D Textを作成して、それぞれNameとMesという名前にして、Playerの下に配置
- Playerをプレハブにする
- File > Save Sceneで、任意の名前でシーンを保存
- File > Save Projectで、プロジェクトを保存
![Unity画面イメージ1](https://raw.githubusercontent.com/tanakaedu/milkcocoa-unity/master/docs/img00_00.png)

## WebPlayerの設定
- File > Build Settingsを呼び出す
- セーブしたシーンを、[Scenes In Build]欄にドラッグ＆ドロップ
- [Player Settings]を押して、ResolutionのDefault Screen WidthとDefault Screen Heightをブラウザに表示したいピクセル数にする(640,360など)
- [Build]を押して、[新しいフォルダ]を押し、webなどのフォルダを作成して、そのフォルダをビルド先に選択する

必要があれば、Unityのプラグインをインストールする。ブロックされた場合は、ブラウザの「今回はすべてのプラグインを実行」などのリンクを押して実行する。

正しく設定できていれば以上でブラウザ上でUnityが動作する。今後は、File > Build Settings > Build And Run でリビルドできる。

## MilkcocoaをUnityのWebページに埋め込む
- [Milkcocoaの公式サイトのチュートリアル](https://mlkcca.com/tutorial/page1.html)にアクセスして、index.htmlを開く
- Buildで保存先に指定したフォルダを開き、web.htmlをコピーして、index.htmlなどに名前を変更する(web.htmlはリビルドするたびにUnityによって上書きされるので、別のファイルに取っておかないとコードが消えてしまう)
- index.htmlをVisual Studioなどで開く
- Milkcocoaのindex.htmlから一部をコピーして、Unityのindex.htmlを以下のように書き換える。

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
	<head>
		<meta http-equiv="Content-Type" content="text/html; charset=utf-8">
		<title>Unity Web Player | mlkcca連携</title>
		<script type='text/javascript' src='https://ssl-webplayer.unity3d.com/download_webplayer-3.x/3.0/uo/jquery.min.js'></script>
        <script src="http://cdn.mlkcca.com/v0.2.8/milkcocoa.js"></script>
        <script src="main.js"></script>
		<script type="text/javascript">
		<!--
		var unityObjectUrl = "http://webplayer.unity3d.com/download_webplayer-3.x/3.0/uo/UnityObject2.js";
		if (document.location.protocol == 'https:')
			unityObjectUrl = unityObjectUrl.replace("http://", "https://ssl-");
		document.write('<script type="text\/javascript" src="' + unityObjectUrl + '"><\/script>');
		-->
		</script>
		<script type="text/javascript">
		<!--
			var config = {
				width: 640, 
				height: 360,
				params: { enableDebugging:"0" }
				
			};
			var u = new UnityObject2(config);

			jQuery(function() {

				var $missingScreen = jQuery("#unityPlayer").find(".missing");
				var $brokenScreen = jQuery("#unityPlayer").find(".broken");
				$missingScreen.hide();
				$brokenScreen.hide();
				
				u.observeProgress(function (progress) {
					switch(progress.pluginStatus) {
						case "broken":
							$brokenScreen.find("a").click(function (e) {
								e.stopPropagation();
								e.preventDefault();
								u.installPlugin();
								return false;
							});
							$brokenScreen.show();
						break;
						case "missing":
							$missingScreen.find("a").click(function (e) {
								e.stopPropagation();
								e.preventDefault();
								u.installPlugin();
								return false;
							});
							$missingScreen.show();
						break;
						case "installed":
							$missingScreen.remove();
						break;
						case "first":
						break;
					}
				});
				u.initPlugin(jQuery("#unityPlayer")[0], "web.unity3d");
			});
		-->
		</script>
		<style type="text/css">
		<!--
		body {
			font-family: Helvetica, Verdana, Arial, sans-serif;
			background-color: white;
			color: black;
			text-align: center;
		}
		a:link, a:visited {
			color: #000;
		}
		a:active, a:hover {
			color: #666;
		}
		p.header {
			font-size: small;
		}
		p.header span {
			font-weight: bold;
		}
		p.footer {
			font-size: x-small;
		}
		div.content {
			margin: auto;
			width: 640px;
		}
		div.broken,
		div.missing {
			margin: auto;
			position: relative;
			top: 50%;
			width: 193px;
		}
		div.broken a,
		div.missing a {
			height: 63px;
			position: relative;
			top: -31px;
		}
		div.broken img,
		div.missing img {
			border-width: 0px;
		}
		div.broken {
			display: none;
		}
		div#unityPlayer {
			cursor: default;
			height: 360px;
			width: 640px;
		}
		-->
		</style>
	</head>
	<body>
		<p class="header"><span>Unity Web Player | </span>mlkcca連携</p>
		<div class="content">
			<div id="unityPlayer">
				<div class="missing">
					<a href="http://unity3d.com/webplayer/" title="Unity Web Player. Install now!">
						<img alt="Unity Web Player. Install now!" src="http://webplayer.unity3d.com/installation/getunity.png" width="193" height="63" />
					</a>
				</div>
				<div class="broken">
					<a href="http://unity3d.com/webplayer/" title="Unity Web Player. Install now! Restart your browser after install.">
						<img alt="Unity Web Player. Install now! Restart your browser after install." src="http://webplayer.unity3d.com/installation/getunityrestart.png" width="193" height="63" />
					</a>
				</div>
			</div>
		</div>
        <input type="text" name="" id="nm" maxlength="16" />
        <textarea name="" id="msg" cols="30" rows="4"></textarea>
        <button name="button" onClick="clickEvent()">send message!</button>
        <ul id="board"></ul>
		
		<p class="footer">&laquo; created with <a href="http://unity3d.com/unity/" title="Go to unity3d.com">Unity</a> &raquo;</p>
	</body>
</html>
```

- Unityのwebページに新規テキストを作成して、main.jsという名前にする
- [Milkcocoaの公式ページ](https://mlkcca.com/tutorial/page1.html)のmain.jsをコピーして、上で作成したmain.jsに貼り付ける
- Milkcocoaにログインして、アプリのJavaScriptコードをコピーして、上のmain.jsの1行目に上書きする
- ブラウザでUnityのwebページフォルダ内のindex.htmlを開く。プラグインがブロックされたら、「今回はすべてのプラグインを実行」を選択して実行。
- テキストエリアに文字を入力して、send buttonで、テキストが送れるかを確認する。まだtextboxの内容は送信されない。

## 送信するデータの仕様
- チャットのサンプルではPush()でメッセージをDataStoreに記録しているが、今回はデータを記録する必要がないので、Send()で送信する。
- 送信のタイミングは、UnityのUpdate()内で、キー操作をチェックして、移動速度が決まったら、JavaScriptの送信メソッドを呼ぶ。
- JavaScriptの送信メソッドは、velxとvelyを受け取り、それにWebページからnmとmsgを取得して、オブジェクトにまとめてSend()する。

## UnityからJavaScriptの命令の呼び出し方
[Unity公式サイトのDOCUMENTATION](http://docs.unity3d.com/Manual/UnityWebPlayerandbrowsercommunication.html)より。

```cs
Application.ExternalCall("JavaScriptのメソッド名","引数");
```

- 引数は1つの文字列のみなので、JSON文字列でvelxとvelyを送信する

## 最初の1回目
- JavaScriptのbuttonを押すと、Unityに自分のIDが送られて、自分用のゲームオブジェクトが生成される


## 他のユーザー情報の受け取り
- JavaScriptでメッセージを受け取る
- Unityの関数を呼び出して、送られてきたデータを記録。登場しているプレイヤーに該当IDがない場合は新規作成
- 各ゲームオブジェクトのUpdate()内で記録されているデータから、自分のIDのものを取り出して移動


## 送信メソッドを作成する


## 送信するデータの内容を書き換える
最初はメッセージのみを送信しているので、設計通り、nm、msg、velx、velyを送信する設計にする。






