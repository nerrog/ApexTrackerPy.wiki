# CallOriginAPI
```py
CallOriginAPI(api_key, PlayerName)
```

## APIタイプ
UNOFFICIAL APEX LEGENDS API

# 戻り値
```
row_json -> 生のjsonデータ
name -> ユーザー名
uid -> UID
pid -> PID
avater -> アバターの画像へのURL
```
# 注意
取得するプレイヤーがApexLegendsをプレイしていることが前提です。

ApexLegendsをプレイしていない場合は[[GetUIDbyName]]からUIDを取得することができます。