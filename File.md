# File

## ファイルアップロード

ファイルの送信には \GuzzleHttp\Post\PostFile インスタンスの作成が必要です。このクラスはファイルシステムに依存しないインターフェースを提供します。

### Guzzle のドキュメント

* [Quickstart](http://guzzle.readthedocs.org/en/latest/quickstart.html)
* [Streams](http://guzzle.readthedocs.org/en/latest/streams.html)

```
// Kintone にアップロードする場合、name属性は 'file' 固定になります
$name     = 'file';
$filename = $_FILES['upload_file']['name'];

// \GuzzleHttp\Post\MultipartBody または \GuzzleHttp\Stream\Stream オブジェクトでも可
$pointer  = $_FILES['upload_file']['tmp_name'];
$content  = fopen($pointer, 'r');

$postfile = new \GuzzleHttp\Post\PostFile($name, $content, $filename);

$request  = new \Kintone\Request($subdomain,$apitoken);

// ファイルをアップロード
$res = (new \Kintone\File\File($request))->postFile($postfile);
if ($res->isSuccess()) {
    // ファイルキーの取得
    $res->getFileKey();
}
```