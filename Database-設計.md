### Userテーブル
***
| カラム名 | 物理名 | 型 | NULL | 初期値 | インデックス |
|:------:|:-------:|:--:|:---:|:------:|:---------:|
|ID|ID|int|Not NULL||PK|
|名前|　	Name|	varchar(256)| not null|
|Eメール|	Email|	varchar(256)|	not null|
|パスワード|	Password|	varchar(16)|	not null|
|年齢　|　	Age|	int|	not null|
|ランク　|	Rank|	int|	not null|	0	|


***

### Logテーブル

***
|カラム名|	物理名	|型|	NULL|	初期値	|インデックス|
|:------:|:-------:|:--:|:---:|:------:|:---------:|
|User_id|user_id|	int|	Not null||PK|
|content|	content|	date time||		null|

# Kanji
|カラム名    |物理名     |型        |NULL      |初期値    |インデックス|
|:---------|:---------|:---------|:---------|:---------|:---------|
|ID        |ID        |int       |Not null  |          |PK        |
|言葉|text|varchar(4)|Not null|
|意味|mean|varchar(256)|Not null|
|他の意味|other_mean|varchar(256)|Null|
|訓読み|kun|varchar(256)|Null|
|音読み|on|varchar(256)|Null|

# Word
|カラム名    |物理名     |型        |NULL      |初期値    |インデックス|
|:---------|:---------|:---------|:---------|:---------|:---------|
|ID        |ID        |int       |Not null  |          |PK        |
|言葉|text|varchar(256)|Not null|
|意味|mean|varchar(256)|Not null|
|発音|pronounce|varchar(256)|Not null|
|テーマ|category_id|int|Not null|

# Character
|カラム名    |物理名     |型        |NULL      |初期値    |インデックス|
|:---------|:---------|:---------|:---------|:---------|:---------|
|ID        |ID        |int       |Not null  |          |PK        |
|文字|text|varchar(4)|Not null|
|言葉の中で文字の位|order|int|Not null|
|漢字|kanji_id|int|Null|

# Category
| カラム名 | 物理名 | 型 | NULL | 初期値 | インデックス |
|:--------|:------|:---|:-----|:-------|:----------|
|ID|id|int|Not null| | PK|
|名前|name|varchar(256)|Not null|
|説明|description |text||

# Test
| カラム名 | 物理名 | 型 | NULL | 初期値 | インデックス |
|:--------|:------|:---|:-----|:-------|:----------|
|ID|id|int|Not null| | PK|
|言葉|word_id|int|Not null|

# Answer
| カラム名 | 物理名 | 型 | NULL | 初期値 | インデックス |
|:--------|:------|:---|:-----|:-------|:----------|
|ID|id|int|Not null| | PK|
|テスト|test_id|int|Not null|
|漢字|kanji_id|int|Not null|

# Result
| カラム名 | 物理名 | 型 | NULL | 初期値 | インデックス |
|:--------|:------|:---|:-----|:-------|:----------|
|ID|id|int|Not null| | PK|
|テスト|test_id|int|Not null|
|言葉の中で文字の位|order|int|Not null|
|選んだ漢字|answer_id|int|Null|
|正|correct|boolean|Not null|False

# Relationship
| カラム名 | 物理名 | 型 | NULL | 初期値 | インデックス |
|:--------|:------|:---|:-----|:-------|:----------|
|ID|id|int|Not null| | PK|
|フォローをする人|follower_id|int|Not null|
|フォローをされる人|followed_id|int|Not null|

# Goal
| カラム名 | 物理名 | 型 | NULL | 初期値 | インデックス |
|:--------|:------|:---|:-----|:-------|:----------|
|ID|id|int|Not null| | PK|
|ゴール|goal|int|Not null|
|最終期限|deadline|datetime|Not null|