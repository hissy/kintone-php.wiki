## 複数のレコードを取得

$request = new \Kintone\Request($subdomain,$apitoken);

$appID = 1;
$res = (new \Kintone\Record\Records($request))->get(['app' => $appID, 'query' => 'order by 作成日時 desc limit 1']);