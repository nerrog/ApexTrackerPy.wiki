# GetApexPlayerStatus
```py
GetApexPlayerStatus(api_key, platform, playerName, *Isuid)
```
platformには機種名(PC,PS4,X1)が入り、playerNameにはユーザー名(Originユーザー名)が入ります。

Isuidオプションは任意で、`True`にするとplayerNameをuidで検索することができるようになります。

## APIタイプ
UNOFFICIAL APEX LEGENDS API

# 戻り値
```
row_json -> 生のjsonデータ
name -> ユーザー名
uid -> UID
avater_url -> Originのアバター画像へのURL
level -> プレイヤーレベル
IsBan -> BanがActiveかどうか
Rank_RP -> ランクマッチ(バトルロイヤル)のRP
CurrentRank -> ランクマッチ(バトルロイヤル)の現在のランク
Arena_Rank_RP -> ランクマッチ(アリーナ)のRP
Arena_Current_Rank -> ランクマッチ(アリーナ)の現在のランク
battlepass_level -> 現在のバトルパスレベル
badges_json -> バッチのjsonデータ
Player_status -> プレイヤーステータスに関する情報のjsonデータ
legends_json -> レジェンドごとのjsonデータ
total_kill -> トータルキル数
total_damage -> トータルダメージ数
```