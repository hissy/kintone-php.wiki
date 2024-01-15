## 複数のレコードを取得

```php
$request = new \Kintone\Request($subdomain,$apitoken);

$appID = 1;
$res = (new \Kintone\Record\Records($request))->get(['app' => $appID, 'query' => 'order by 作成日時 desc limit 1']);
echo $res->getRecords()[0]['作成日時']['value']);
```

クエリの書き方は、公式ドキュメントを参考してください。
https://cybozu.dev/ja/kintone/docs/overview/query/

## 複数のレコードを登録

```php
$records = new \Kintone\Record\Records($request);
$records->postRecords($appID, [
    [
        'yourFieldKey' => [
            'value' => 'your_value',
        ],
    ],
    [
        'yourFieldKey' => [
            'value' => 'your_value_2',
        ],
    ],
]);
```