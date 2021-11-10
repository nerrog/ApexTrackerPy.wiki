# GetApexServerStatus
```py
GetApexServerStatus(api_key)
```

## APIタイプ
UNOFFICIAL APEX LEGENDS API

## 注意
> 警告
このAPIからのデータを表示するときは、「https://apexlegendsstatus.com 」へのクリック可能なリンクを配置するか、「Data fromapexlegendsstatus.com」などのメッセージを表示する必要があります。そうしないと、キーが一時停止される場合があります。

>[Documentation](https://apexlegendsapi.com/documentation.php#buttons-section)から引用

# 戻り値
```
row_json -> 生のjsonデータ
Origin_login -> "Origin_login"サーバーステータス取得専用関数
EA_novafusion -> "EA_novafusion"サーバーステータス取得専用関数
EA_accounts -> "EA_accounts"サーバーステータス取得専用関数
ApexOauth_Crossplay -> "ApexOauth_Crossplay"サーバーステータス取得専用関数
CSServer -> "CSServer"サーバーステータス取得専用関数
```

## サーバーステータス取得専用関数について
例えばApexOauth_Crossplayだと
```py
response = ApexTrackerPy.GetApexServerStatus(api_key)
ApexServer_Asia = response.ApexOauth_Crossplay("Asia")
print("ステータス"+ApexServer_Asia["Status"])
print(f"HTTPステータスコード:"+str(ApexServer_Asia["HTTPCode"]))
print(f"ping:"+str(ApexServer_Asia["ResponseTime"]))
```

引数には地域やプラットフォーム(CSServerのみ)をstrで指定します

また、CSServerのdictの値はStatusしかありません

引数に使える文字は以下の通りです

### 取得できる地域
* EU_West
* EU_East
* US_West
* US_Central
* US_East
* SouthAmerica
* Asia

### 取得できるプラットフォーム
* Playstation_Network
* Xbox_Live