# Flyway

起動コマンド

```
gradle flywayMigrate
```

## トラブル

### デバックなどでDBが利用中

```
Execution failed for task ':flywayMigrate'.
> Error occurred while executing flywayMigrate
  Unable to obtain Jdbc connection from DataSource (jdbc:h2:file:./.data/sample) for user 'sa': データベースが       使用中です: "/Users/mitsuruog/workspace/spring-boot-sample/.data/sample.mv.db". 可能な解決策: 他の接続を全て閉じる; サーバモードを使う
  Database may be already in use: "/Users/mitsuruog/workspace/spring-boot-sample/.data/sample.mv.db". Possible solutions: close all other connection(s); use the server mode [90020-187]
  データベースが使用中です: "/Users/mitsuruog/workspace/spring-boot-sample/.data/sample.mv.db". 可能な解決策: 他の接続を全て閉じる; サーバモードを使う
  Database may be already in use: "/Users/mitsuruog/workspace/spring-boot-sample/.data/sample.mv.db". Possible solutions: close all other connection(s); use the server mode [90020-187]
  The file is locked: nio:/Users/mitsuruog/workspace/spring-boot-sample/.data/sample.mv.db [1.4.187/7]
```

DBを使っているプロセスを止める

### SQL格納用のLocation間違い

```
Execution failed for task ':flywayMigrate'.
> Error occurred while executing flywayMigrate
  Unable to scan for SQL migrations in location: classpath:db/migration
  Unable to determine URL for classpath location: db/migration (ClassLoader: java.net.URLClassLoader@2ab5afc7)
```

Spring boot の場合、`resources/db/migration`なので、確認すること

### Schemaのバージョン差異

```
Execution failed for task ':flywayMigrate'.
> Error occurred while executing flywayMigrate
  Found non-empty schema "PUBLIC" without metadata table! Use baseline() or set baselineOnMigrate to true to initialize the metadata table.
```

flywayは内部でSchemaのバージョンを管理しているため、差異があると発生する。
ひとまず、全履歴をクリアしてやり直す場合は、`flywayClean`をすればOK。

```
gradle flywayClean flywayMigrate
```