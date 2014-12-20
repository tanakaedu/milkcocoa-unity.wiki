# 作業メモ
- [Milkcocoa 公式サイト](https://mlkcca.com/?lang=en)
- 新規作成でユーザー登録
 - メールアドレスとパスワードを登録
 - メールを開いて、認証のリンクをクリック
- 公式サイトに戻って、メールアドレスとパスワードでログイン


# チュートリアル
- [Milkcocoa 公式のチュートリアル](https://mlkcca.com/tutorial/page1.html)を見て、一通り操作してみる。
- エディタは何でもよいが、保存するときはUTF-8で保存すること。


# Unityからどうやって使うか
- JavaScript部分がUnityから直接動かせるか不明。
- [Unity公式のこちら](http://docs.unity3d.com/Manual/UnityWebPlayerandbrowsercommunication.html)をみると、BrowserとUnityのWeb Playerで連携ができそう。
- Web Player以外で動かしたい場合は、データの受け渡し用のWebページを作成して、そのページにUnityからアクセスする方法もあるかも。
 - 以下で、Node.jsを使ってMilkcocoaをサーバで動かすことができるとのこと。WebAPI的にMilkcocoaとやりとりできるようにすれば、Web Playerを使わなくてよさそう。
[n0bisuke フロント開発でメチャ活躍するMilkcocoaがサーバー側(Node.js)でも活躍してくれた。](http://qiita.com/n0bisuke/items/c6fa760e4bb480e95d2f)


# Milkcocoaを利用するメリット・デメリット
- Web Playerでよい場合は簡単そう。
- Unity自身も通信のコンポーネントは持っているので、手間がかかるようであればMilkcocoaを利用するメリットは少ないかもしれない。


# UnityからJavaScriptの命令の呼び出し方
[Unity公式サイトのDOCUMENTATION](http://docs.unity3d.com/Manual/UnityWebPlayerandbrowsercommunication.html)より。
```cs
Application.ExternalCall("JavaScriptのメソッド名","引数");
```
- 引数は文字列を1つだけなので、CSVなどを利用。


# その他メモ
- フリープランでは同時接続数は20まで(2014/10/31現在)



