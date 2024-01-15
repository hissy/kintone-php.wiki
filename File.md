# File

## ファイルアップロード

ファイルの送信には `\GuzzleHttp\Psr7\UploadedFile` インスタンスの作成が必要です。このクラスはファイルシステムに依存しないインターフェースを提供します。

### Guzzle のドキュメント

```
$file = new UploadedFile(
    __DIR__ . '/SamplePDFFile.pdf',
    filesize(__DIR__ . '/SamplePDFFile.pdf'),
    UPLOAD_ERR_OK,
    'SamplePDFFile.pdf',
    'application/pdf'
);

// ファイルをアップロード
$res = (new \Kintone\File\File($request))->postFile($postfile);

// ファイルキーの取得
$res->getFileKey();
```