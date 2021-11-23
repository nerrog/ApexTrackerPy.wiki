# GetApexPlayerStatus
```py
GetApexPlayerStatus(api_key, platform, playerName, *Isuid)
```
platformには機種名(PC,PS4,X1,SWITCH)が入り、playerNameにはユーザー名(Originユーザー名)が入ります。

Isuidオプションは任意で、`True`にするとplayerNameをuidで検索することができるようになります。

## APIタイプ
UNOFFICIAL APEX LEGENDS API

## 注意
Nintendo Switchを指定する場合はプレイヤーネームでは取得できません。[Apex Legends Clubs stats](https://apexlegendsstatus.com/clubs)のクラブ一覧のURLからUIDを取得してUIDを関数のオプションに渡します。

Club APIがいずれ開放されると思うのでそこからUIDを取得できると良いかなと思っています。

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
lobbyState -> ロビーの状態
IsOnline -> オンラインか
IsInGame -> ゲーム内か
canJoin -> 参加可能か
PartyFull -> パーティーがいっぱいか
Selected_legend -> 選択中のレジェンド
CurrentState -> 現在の状態
```