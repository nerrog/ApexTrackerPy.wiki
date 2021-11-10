# GetApexPlayerStatus_TRN
```py
GetApexPlayerStatus_TRN(api_key, platform, playerName)
```
platformには機種名(origin,psn,xbl)が入り、playerNameにはユーザー名(Originユーザー名)が入ります。

## APIタイプ
Apex Legends API - Tracker Network APIs for Developers

# 戻り値
```
row_json -> 生のjsonデータ
platformUserId -> プラットフォームのユーザー名
activelegend -> 選択中のレジェンド
userlevel -> アカウントレベル
totalkill -> トータルキル数
totaldamage -> トータルダメージ数
totalheadshots -> トータルヘッドショット数
CurrentRank -> 現在のRP(バトルロイヤル)
CurrentRankScore -> 現在のRP(バトルロイヤル)
ArenaRankedName -> 現在のランク(アリーナランク)
ArenaRankedScore -> 現在のAP(アリーナランク)
legends_json -> レジェンドごとのjsonデータ
```
