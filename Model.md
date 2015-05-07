データベース情報

Event
-----
イベント情報

|  # | カラム名    | 種別   | 内容                         |
|----|-------------|--------|------------------------------|
|  1 | eventName   | String | イベント名                   |
|  2 | startDate   | String | イベント開始日時             |
|  3 | endDate     | String | イベント終了日時             |
|  4 | mgrName     | String | イベント管理者情報           |
|  5 | venue       | String | 開催場所                     |
|  6 | attendees   | Array  | イベント参加者情報の配列          |
|  7 | cancels     | Array  | イベント参加者キャンセル情報の配列 |
|  8 | abstraction | String | イベント概要                 |
|  9 | comment     | String | イベント詳細                 |
| 10 | createdBy   | Object | イベント作成者情報           |
| 11 | createDate  | Date   | イベント情報作成日時         |
| 12 | updateDate  | Date   | イベント情報更新日時         |


### attendees ###
イベント参加者情報

| # | カラム名     | 種別            | 内容         |
|---|--------------|-----------------|--------------|
| 1 | id           | Schema.ObjectId | id           |
| 2 | userName     | String          | ユーザ名     |
| 3 | comment      | String          | コメント     |
| 4 | attendeeDate | Date            | 参加登録日時 |

### cancels ###
イベント参加者キャンセル情報

| # | カラム名     | 種別            | 内容         |
|---|--------------|-----------------|--------------|
| 1 | id           | Schema.ObjectId | id           |
| 2 | userName     | String          | ユーザ名     |
| 3 | comment      | String          | コメント     |
| 4 | cancelDate | Date            | 参加キャンセル日時 |


### createdBy ###
イベント作成者情報

| # | カラム名     | 種別            | 内容         |
|---|--------------|-----------------|--------------|
| 1 | id           | Schema.ObjectId | id           |
| 2 | userName     | String          | ユーザ名     |
