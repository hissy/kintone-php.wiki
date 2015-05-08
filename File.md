# File

## ファイルアップロード

ファイルの送信には \GuzzleHttp\Post\PostFile インスタンスの作成が必要です。→ [Guzzle のドキュメント](http://guzzle.readthedocs.org/en/latest/index.html)

```
$pointer  = $_FILES['upload_file']['tmp_name'];
$name     = $_FILES['upload_file']['name'];
$postfile = new \GuzzleHttp\Post\PostFile('file', fopen($pointer, 'r'), $name);

$request  = new \Kintone\Request($subdomain,$apitoken);
$uploader = new \Kintone\File\File($request);

// ファイルをアップロード
$res = $uploader->postFile($postfile);
if ($res->isSuccess()) {
    // ファイルキーの取得
    $res->getFileKey();
}
```