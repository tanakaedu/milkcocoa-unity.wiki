# Unityで基本的な状態を作成
- Unityで新規プロジェクトを作成(milkunityなど)
- File > Save Sceneで、任意の名前でシーンを保存(milkunityなど)

## WebPlayerを設定する
- File > Build Settingsを呼び出す
- セーブしたシーンを、[Scenes In Build]欄にドラッグ＆ドロップ
- [Player Settings]を押して、ResolutionのDefault Screen WidthとDefault Screen Heightをブラウザに表示したいピクセル数にする(640,360など)
- [Build]を押して、[新しいフォルダ]を押し、webなどのフォルダを作成して、そのフォルダをビルド先に選択する

必要があれば、Unityのプラグインをインストールする。ブロックされた場合は、ブラウザの「今回はすべてのプラグインを実行」などのリンクを押して実行する。
正しく設定できていれば以上でブラウザ上でUnityが動作する。今後は、File > Build Settings > Build And Run でリビルドできる。


## シーンを作成する
- [GameObject]>[Create Other]>[Directional Light]で平行光を設定。
- [Game]ビューの[Free Aspect]をクリックして、[Web(640x360)]を選択。
- [Hierarchy]ビューから[Main Camera]を選択して、[Position]のYを0にする。
- Cubeで画面の外に枠を作る
- プレイヤー代わりのSphereを作成し、Playerとい名前にする
- Playerの子供に2つ3D Textを作成して、それぞれNameとMesという名前にして、Playerの下に配置
 - Character Sizeを0.3、Anchorをupper centerにして、縦方向はPositionのYで調整する。
- TagをPlayerに変更する。
- Component>Physics>Rigidbodyを選択して、リジッドボディを追加する
- RigidbodyのInspectorからUse Gravityのチェックを外す
- Playerをプレハブにする
- Playerをプレハブ化したら、[Hierarchy]の[Player]は削除する
- File > Save Projectで、プロジェクトを保存
![Unity画面イメージ1](https://raw.githubusercontent.com/tanakaedu/milkcocoa-unity/master/docs/img00_00.png)


# MilkcocoaをUnityのWebページに埋め込む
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
- テキストエリアに文字を入力して、send buttonでテキストが送れるかを確認する。


![Unity画面イメージ2](https://raw.githubusercontent.com/tanakaedu/milkcocoa-unity/master/docs/img00_01.png)

