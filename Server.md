# サーバ側
ssh後DBに入るときに使う
mysql -u root -p
パスワード：mariadb

scp：gitを介さずにサーバに直接ファイルを転送
scp ./filename jog:~/softwea6/server/DB/src

git
git add *
git commit -m "commit message"
git push origin

SQL
指定したテーブル名に入っているすべてのデータ参照
SELECT * FROM テーブル名

指定したテーブル名のCREATE文を表示
SHOW CREATE TABLE テーブル名

テーブル名を表示
SHOW TABLES

INSERT INTO VALUES(value1, value2, ... )

DELETE from table_name

UPDATE table_name set col1=val1, col2=val2, …

キック
現在ログインしているユーザ(プロセスID)を表示
$ ps -ef | grep pts
ec2-user 23974 23973  0 12:56 pts/1    00:00:00 -bash
調べたプロセスIDを指定して殺す
$ kill -9 pid


