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
### Kanjiテーブル
***
| カラム名 | 物理名 | 型 | NULL | 初期値 | インデックス |
|:------:|:-------:|:--:|:---:|:------:|:---------:|
|ID|ID|int|Not NULL||PK|
| |　	|	| |
| |	|	| |
| |	|	| |
| |　	|	| |
| |	|	| | |


***
### Logテーブル

***
|カラム名|	物理名	|型|	NULL|	初期値	|インデックス|
|:------:|:-------:|:--:|:---:|:------:|:---------:|
|User_id|user_id|	int|	Not null||PK|
|content|	content|	date time||		null|