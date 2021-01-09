# コマンド一覧
ssh後DBに入るときに使う
```
mysql -u root -p
```
パスワード：mariadb

scp：gitを介さずにサーバに直接ファイルを転送
```
scp ./filename jog:~/softwea6/server/DB/src
```

gitの順番
```
git add *
git commit -m "commit message"
git push origin
```

SQL関係

指定したテーブル名に入っているすべてのデータ参照
```sql
SELECT * FROM テーブル名
```

指定したテーブル名のCREATE文を表示
```sql
SHOW CREATE TABLE テーブル名
```

テーブル名を表示
```sql
SHOW TABLES
```
作った表に値を入れる
```sql
INSERT INTO VALUES(value1, value2, ... )
```

表からデータを消す
```sql
DELETE from table_name
```

表の値を指定して更新する
```sql
UPDATE table_name set col1=val1, col2=val2, …
```

キックするには
現在ログインしているユーザ(プロセスID)を表示
```
$ ps -ef | grep pts
ec2-user 23974 23973  0 12:56 pts/1    00:00:00 -bash
```

調べたプロセスIDを指定して殺す
```
$ kill -9 pid
```

caster.cのコンパイル

```
gcc caster.c bin/calorie.o -lmysqlclient -L/usr/lib64/mysql
```

## データベースのコピー

joggingをtest_dbにコピーするコマンド

```
$ mysqldump -u root -p jogging > jogging.dump.sql
$ mysqladmin -u root -p create test_db
$ mysql -u root -p test_db < jogging.dump.sql
```