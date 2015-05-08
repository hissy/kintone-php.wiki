# Record

## レコードの取得

```php
$request = new \Kintone\Request($subdomain,$apitoken);

$appID = 1;
$recordID = 1;
$res = (new \Kintone\Record\Record($request))->getByID($appID,$recordID);

if ($res->isSuccess()) {
    $record = $res->getRecord();
}
```

## レコードの登録

```php
$request = new \Kintone\Request($subdomain,$apitoken);

$appID = 1;
$array = [
    'foo' => ['value' => 'bar']
];

$res = (new \Kintone\Record\Record($request))->postRecord($appID, $array);
```

## レコードの更新

開発中