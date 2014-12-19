# 作業メモ
- [公式サイト](https://mlkcca.com/?lang=en)
- 新規作成でユーザー登録
 - メールアドレスとパスワードを登録
 - メールを開いて、認証のリンクをクリック
- 公式サイトに戻って、メールアドレスとパスワードでログイン

# チュートリアル
- [公式のチュートリアル](https://mlkcca.com/tutorial/page1.html)を見て、一通り操作してみる。
- エディタは何でもよいが、保存するときはUTF-8で保存すること。


# Unityからどうやって使うか
- javascript部分がUnityからは動かないだろうから、Webブラウザとの連携が必要と思われる。
- [こちら](http://docs.unity3d.com/Manual/UnityWebPlayerandbrowsercommunication.html)をみると、BrowserとUnityのWeb Playerで連携ができそう。
- Web Player以外で動かしたい場合は、データの受け渡し用のWebページを作成して、そのページにUnityからアクセスする方法もあるかも。
 - 以下で、Node.jsを使ってMilkcocoaをサーバで動かすことができるとのこと。WebAPI的にMilkcocoaとやりとりできるようにすれば、Web Playerを使わなくてよさそう。
[n0bisuke フロント開発でメチャ活躍するMilkcocoaがサーバー側(Node.js)でも活躍してくれた。](http://qiita.com/n0bisuke/items/c6fa760e4bb480e95d2f)


# 利用するメリット・デメリット
- Web Playerでよい場合は簡単そう。
- Unity自身も通信のコンポーネントは持っているので、手間がかかるようであれば、あえてmilkcocoaを利用するメリットは低いかもしれない。


# その他メモ
- フリープランでは同時接続数は20まで(2014/10/31現在)


