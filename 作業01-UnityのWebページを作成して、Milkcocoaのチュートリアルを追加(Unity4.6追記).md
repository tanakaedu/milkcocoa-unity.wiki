[前へ](https://github.com/tanakaedu/milkcocoa-unity/wiki/%E4%BD%9C%E6%A5%AD00-%E6%96%B9%E9%87%9D%E3%81%AE%E7%A2%BA%E8%AA%8D) | 
[次へ](https://github.com/tanakaedu/milkcocoa-unity/wiki/%E4%BD%9C%E6%A5%AD02-JavaScript%E3%81%8B%E3%82%89Unity%E3%81%AE%E9%96%A2%E6%95%B0%E3%82%92%E5%91%BC%E3%81%B3%E5%87%BA%E3%81%99%E3%83%86%E3%82%B9%E3%83%88%28Unity4.6%E8%BF%BD%E8%A8%98%29)

# Unityで基本的な状態を作成
- Unityで新規プロジェクトを作成(milkunityなど)
- [File]>[Save Scene]で、任意の名前でシーンを保存(milkunityなど)

## WebPlayerを設定する
- [File]>[Build Settings]を呼び出す。
- 保存したシーンを、[Scenes In Build]欄にドラッグ＆ドロップ。
- [Platform]欄から[Web Player]を選択して、[Switch Platform]を押す。
- [Player Settings]を押して、[Inspector]ビューにPlayer Settingsを表示。
- [Resolution and Presentation]を開き、[Resolution]の[Default Screen Width]と[Default Screen Height]をブラウザに表示したいピクセル数にする(640,360など)。
- [Build]を押して、[新しいフォルダ]を押し、「web」などのフォルダを作成して、そのフォルダをビルド先に選択する。

以上で、webフォルダ内にUnityをWebブラウザで動かすためのデータが出力される。

- webフォルダを開き、web.htmlをダブルクリックして、Unityがブラウザ上で起動するか確認する。
- 必要な場合は、UnityのWeb Playerプラグインをインストールしてから、再読み込みを行う。
- ActiveXなどの実行がブロックされた場合は、ブラウザの「今回はすべてのプラグインを実行」などのリンクを押して実行する。

正しく設定できていれば以上でブラウザ上でUnityが動作する。今後は、[File]>[Build Settings]>[Build And Run]でリビルドできる。


## シーンを作成する
- [Game]ビューの[Free Aspect]をクリックして、[Web(640x360)]を選択。
- [Hierarchy]ビューから[Main Camera]を選択して、[Position]のYを0にする。
- [GameObject]>[Create Other]>[Directional Light]で平行光を設定。
- [GameObject]>[Create Other]>[Cube]で立方体を作成して、画面の外に枠を作る。
![Unity画面イメージ1](https://raw.githubusercontent.com/tanakaedu/milkcocoa-unity/master/docs/img01_00.png)
- 作成した枠は、Frameなどの名前で空のゲームオブジェクトを作成して、その子供にしておくと整理しやすい。
- [GameObject]>[Create Other]>[Sphere]を作成して、「Player」という名前にする。
- [Tag]を[Player]に変更する。
- [Player]を選択してから、[Component]>[Physics]>[Rigidbody]を選択して、リジッドボディを追加する。
- [Inspector]ビューの[Rigidbody]欄の[Use Gravity]のチェックを外す。
- 【Unity4.5】[GameObject]>[Create Other]>[3D Text]で3D Textを2つ作成して、[Player]の子供にする。
- 【Unity4.6】[GameObject]>[UI]>[Text]で、Textを2つ作成する。[Canvas]が自動的に生成され、[Text]はその下に作成される。
- 作成したTextの名前を、「Name」と「Mes」という名前にして、[Player]の下に配置(Unity4.6では[Canvas]ごと[Player]の子供にする)。
 - 【Unity4.5】[Character Size]を0.3、[Anchor]を[upper center]にして、縦方向は[Position]の[Y]で調整する。
 - 【Unity4.6】[Text]の[Inspector]は下にスクロールできる。[Font Size]で大きさを調整、配置を左右中央、[Color]を見やすい色にし、[Pos Y]で見やすい位置に配置する。
![Unity画面イメージ1](https://raw.githubusercontent.com/tanakaedu/milkcocoa-unity/master/docs/img01_01.png)
- [File]>[Save Scene]と[File]>[Save Project]で、保存しておく。
![Unity画面イメージ2](https://raw.githubusercontent.com/tanakaedu/milkcocoa-unity/master/docs/img00_00.png)


# MilkcocoaをUnityのWebページに埋め込む
- 先に生成したwebフォルダを開き、web.htmlをコピーして、index.htmlなどに名前を変更する(web.htmlはリビルドするたびにUnityによって上書きされるので、別のファイルに取っておかないとコードが消えてしまう)
- index.htmlを開いて、Milkcocoaの読み込みと、テキストエリア、ボタンを追加する。以下に合成したものを示すので、コピペすればよい。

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
		<p class="footer">&laquo; <a href="https://mlkcca.com/" title="Go to Milkcocoa">Milkcocoa</a> &raquo;</p>
	</body>
</html>
```

- 追加したコードは以下の緑色の6行。
![Unity画面イメージ3](https://raw.githubusercontent.com/tanakaedu/milkcocoa-unity/master/docs/img01_02.png)
- [名前を付けて保存]などで、文字コードを[UTF-8(BOM無)]や[UTF-8N]にする。

- webフォルダ内に新規テキストを作成して、「main.js」というファイル名にする。文字コードは[UTF-8(BOM無)]や[UTF-8N]。
- [Milkcocoaの公式ページ](https://mlkcca.com/tutorial/page1.html)のmain.jsをコピーして、上で作成したmain.jsに貼り付ける。
- Milkcocoaにログインして、このサンプル用のアプリを作成して、概要にあるJavaScriptコードをコピーして、main.jsの1行目に上書きする。
- ブラウザでwebページフォルダ内のindex.htmlを開く。プラグインがブロックされたら、「今回はすべてのプラグインを実行」を選択して実行。
- テキストエリアに文字を入力して、[send button]でテキストが送れるかを確認する。

Unityの画面の下で、Milkcocoaのチャットが実行できればOK。

![Unity画面イメージ2](https://raw.githubusercontent.com/tanakaedu/milkcocoa-unity/master/docs/img00_01.png)

[前へ](https://github.com/tanakaedu/milkcocoa-unity/wiki/%E4%BD%9C%E6%A5%AD00-%E6%96%B9%E9%87%9D%E3%81%AE%E7%A2%BA%E8%AA%8D) | 
[次へ](https://github.com/tanakaedu/milkcocoa-unity/wiki/%E4%BD%9C%E6%A5%AD02-JavaScript%E3%81%8B%E3%82%89Unity%E3%81%AE%E9%96%A2%E6%95%B0%E3%82%92%E5%91%BC%E3%81%B3%E5%87%BA%E3%81%99%E3%83%86%E3%82%B9%E3%83%88%28Unity4.6%E8%BF%BD%E8%A8%98%29)
