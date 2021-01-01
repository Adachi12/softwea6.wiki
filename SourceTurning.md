# チューニング

あるテーブルに対して問い合わせをする(SELECT, INSERT, UPDATE, DELETE)ための関数を**アクセス関数**と呼ぶことにする．  
アクセス関数を記述するソースファイルはデータテーブルごとに1つ作る．つまり，一つのソースファイルの中には**特定の**テーブルに対するアクセス関数がいくつかあることになる．  
ただしそのアクセス関数のなかで，実際にSQL文を使ってデータベースにアクセスする処理は抽象化する．そのために，4つのテーブルのアクセス関数を記述する4つのソースファイルに加えて，データベースへ実際にアクセスを行い，呼び出し元へアクセス結果を返すような関数群を別で定義する．  

それに加えて，ユーザからのリクエストを受け取って，各アクセス関数にリクエストを送信するためのプロセスも用意する．このファイルはsubmain.cとする．subをつけたのは，main関数で生成するプロセスで，このsubmain.cで記述されたプロセスを監視し，万が一の異常終了に対処するためである．

## ソースファイルのまとめかたについて

c言語で記述するソースファイルは以下の6つ．

* submain.c
* calorie.c
* saved_route.c
* usedlog.c
* user.c
* db_access.c

これとは別に，全てのテーブルの属性を列挙した構造体，および関数宣言を記述したヘッダファイルを用意する．  
上記の6つのソースファイルはこのヘッダファイルをincludeしてもらう．そのため，ヘッダファイルの中では重複定義の回避をお忘れなく．ヘッダファイルの内容を以下のようにすれば良い．

```c
#ifndef jog_h
      .....
      .....
  
#endif
```

jog_gは任意の記号定数であるが，他のヘッダファイルと重複しない記号定数を用いる必要がある点には注意．  

## ヘッダファイルの内容

* 重複定義の回避
* 各テーブルの構造体の定義
* 全関数の宣言

## アクセス関数群について

訂正しなければならない内容は次の通り．

* user.cにて，sql_strの長さを511としたため，全てのアクセス関数にてsql_strの長さは511で統一する．
* include文を追加し，それに伴って余分となる宣言・定義を削除．
* 各関数(〇〇_insertや〇〇_updateなど)の処理内容は以下の通り．
    1. 引数を受け取ってSQL文を合成する．
    2. 合成したSQL文を引数にして，db_access.cの関数(`db_access(char *sql_str[511])`)を呼び出す．
    3. 返り値をそのままsubmain.cに返す．
* select文以外を発行した場合は，処理に成功したか失敗したかをint型で返す．
    * 0 : success
    * 1 : failed
* select文を発行した場合は，取得してきたデータ構造体を返り値の型とする．
    * これに伴って，各構造体の名前もテーブル名と同じ，メンバ変数名もテーブルの属性名と同じにする．
    * ただし，実際のテーブルの型と構造体の型が異なるフィールドはあるため注意．
    * なお，char型配列については，null文字を考慮して実際のデータベースの制限文字数より1文字多い値にしている．また，ASCIIコードにない文字は1文字8バイトとして計算している．
    * blob型については，バイナリデータを扱う型らしい．データベースを見るとtinyblob型となっており，これは255バイトまで格納できる．つまりchar型で言えば254文字(+null文字)の配列が格納できることになる．

以下，各テーブルの定義をまとめる．

### USER_TABLE型

|Filed|Type|
|-|-|
|id|int|
|login_name|char(11)|
|pass|char(33)|
|name|char(256)|
|weight|double|
|height|double|
|age|int|
|sex|int(0:女性, 1:男性)|
|birth|char(11)|
|goal_weight|float|
|goal_term|date|
|mail_address|char(31)|

### USEDLOG_TABLE型

|Filed|Type|
|-|-|
|id|int|
|jog_datetime|char(20)|
|jog_distance|double|
|jog_time|car(9)|
|burned_calorie|int|

### SAVED_ROUTE_TABLE型

|Filed|Type|
|-|-|
|id|int|
|saved_route1|char(31)|
|saved_route2|char(31)|
|saved_route3|char(31)|
|saved_route4|char(31)|
|saved_route5|char(31)|

### CALORIE_TABLE型

|Filed|Type|
|-|-|
|food|int|
|food_name|char(256)|
|food_calorie|int|


## データベースアクセスについて

