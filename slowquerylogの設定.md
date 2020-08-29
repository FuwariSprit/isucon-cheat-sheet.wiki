`/etc/my.cnf.d`に設定を追記  
ない場合は、`$mysql --help`参照

以下の内容を追記
```
[mysqld]
slow_query_log=1
slow_query_log_file=/var/log/mysql/slow.log
long_query_time=0.1
log_queries_not_using_indexes=ON
```

設定の確認
`mysql> show variables like '%slow%';`