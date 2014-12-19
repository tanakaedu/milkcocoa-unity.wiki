

# 送信するデータの仕様
- チャットのサンプルではPush()でメッセージをDataStoreに記録しているが、今回はデータを記録する必要がないので、Send()で送信する。
- 送信のタイミングは、UnityのUpdate()内で、キー操作をチェックして、移動速度が決まったら、JavaScriptの送信メソッドを呼ぶ。
- JavaScriptの送信メソッドは、velxとvelyを受け取り、それにWebページからnmとmsgを取得して、オブジェクトにまとめてSend()する。

# UnityからJavaScriptの命令の呼び出し方
[Unity公式サイトのDOCUMENTATION](http://docs.unity3d.com/Manual/UnityWebPlayerandbrowsercommunication.html)より。

```cs
Application.ExternalCall("JavaScriptのメソッド名","引数");
```

- 引数は1つの文字列のみなので、JSON文字列でvelxとvelyを送信する

# 最初の1回目
- JavaScriptのbuttonを押すと、Unityに自分のIDが送られて、自分用のゲームオブジェクトが生成される


# 他のユーザー情報の受け取り
- JavaScriptでメッセージを受け取る
- Unityの関数を呼び出して、送られてきたデータを記録。登場しているプレイヤーに該当IDがない場合は新規作成
- 各ゲームオブジェクトのUpdate()内で記録されているデータから、自分のIDのものを取り出して移動


# 送信メソッドを作成する


# 送信するデータの内容を書き換える
最初はメッセージのみを送信しているので、設計通り、nm、msg、velx、velyを送信する設計にする。



- ログイン:login(user)
 - milkcocoaから、ユーザー名とメッセージをUnityのlogin(user)に送る。
 - entryPlayer(名前,メッセージ,Vector3,true)として、プレイヤーを生成。
 - 同じ名前のプレイヤーがいたらエラーを返す。
 - 成功したら、成功を返す。
 - 最初の通信が成功したら、ユーザー名は変更不可にする(readOnly = false)

- ユーザー登録：entryPlayer(名前,メッセージ,Vector3,本人フラグ))
 - 登録済みかをチェック
 - 登録済みの時で、本人フラグがtrueの時、エラーを返す。
 - 送られてきたユーザー名でオブジェクトを生成して、名前、メッセージ、座標、本人フラグを記録する。

- 座標送信：sendPlayerData(名前、メッセージ、x,y,z)
 - UnityからJavaScriptを呼び出す
 - JSON送信

- 座標反映：sendReceivedData(名前、メッセージ、x,y,z)
 - JavaScriptから呼び出す。
 - milkcocoaで受け取った名前、メッセージ、x,y,zをUnityに渡す



