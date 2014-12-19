# ここでやること
- プレイヤーの情報を、一定時間ごとにmilkcocoaに送信する
- milkcocoaに届いたデータを、Unityに送る
- Unityで、送られてきたデータから、他プレイヤーの生成、メッセージの設定、座標の記憶を行う

# プレイヤーの情報を、一定時間ごとにmilkcocoaに送信する
## JavaScriptの作業
### Unityから呼び出すmilkcocoaの送信関数sendMyData()を作成する
- main.jsをエディタで開く。
- 以下の関数を追加する。
````javascript
function sendMyData(dt) {
  chatDataStore.send(dt);
}
````

### milkcocoaから届いたデータをUnityのupdateData()に渡す
- main.jsの届いたメッセージを

## Unityの作業





