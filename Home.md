# 基本的な使い方

Kintone APIへの接続に必要なのは、cybozu.com のサブドメインと、[APIトークン](https://cybozudev.zendesk.com/hc/ja/articles/202463840)です。この２つを `\Kintone\Request` クラスに渡すと準備完了です。

```php
// サブドメイン
$subdomain = '012ab';
// APIトークン
$apitoken  = 'BuBNIwbRRaUvr33nWXcfUZ5VhaFsJxN0xH4NPN92';
// 初期設定
$request = new \Kintone\Request($subdomain,$apitoken);
```

作成した `\Kintone\Request` インスタンスを `\Kintone\Object` インスタンスに渡すことで、APIとのやりとりが可能になります。APIの指定は、`setCommand()` メソッドで行ないます。APIのURIが

```
https://(サブドメイン名).cybozu.com/k/v1/app.json
```

の場合は、`app` を指定します。

リクエストヘッダはSDKが処理しますので、気にする必要はありません。

リクエストボディは配列で指定します。リクエストは `get()` メソッドまたは `post()` メソッドで行ないます（その他は未実装です）。

```php
$obj = new \Kintone\Object($request);
// APIの指定
$obj->setCommand('app');
// 配列でパラメーターを指定して GET リクエストを送信
$appID = 1;
$res = $obj->get(['id' => $appID]);
```

リクエストが成功したかどうか（レスポンスコードが200かどうか）は `isSuccess()` で確認できます。失敗した場合は、ステータスコードとメッセージを取得できます。

レスポンスからプロパティを取得するには、`getValue()` メソッドを使います。プロパティ名の先頭を大文字にして先頭に `get` を追加した短縮メソッドでも取得できます。

```php
// リクエストが成功したかどうか
if ($res->isSuccess()) {
    // アプリ名 "name" の表示
    echo $res->getValue('name');
    // この書き方でも "name" プロパティの値を取得できる
    echo $res->getName();
    // アプリの説明 "description" の表示
    echo $res->getDescription();
} else {
    // ステータスコードの表示
    echo $res->getStatusCode();
    // エラーメッセージの表示
    echo $res->getMessage();
}
```

URIごとにショートカット用のクラスが用意されています。アプリ情報の取得であれば `\Kintone\App\App` クラスです。

```php
$appID = 1;
$app = new \Kintone\App\App($request);
$res = $app->getByID($appID);
if ($res->isSuccess()) {
    echo $res->getName();
}
```

メソッドチェインを用いてさらに簡略に記述することもできます。

```php
echo (new \Kintone\App\App(new \Kintone\Request($subdomain,$apitoken)))->getByID(1)->getName();
```

その他のクラスについては、各Wikiページをご覧ください。

## Kintone APIの詳細は公式ドキュメントをご覧ください

https://cybozudev.zendesk.com/hc/ja/categories/200147600-kintone-API