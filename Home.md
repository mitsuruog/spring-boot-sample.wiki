# やったことのメモ

Java素人なんでメモ

## 環境構築InteliJ

## Spring boot で Hello world

## Herokuへデプロイ

## postgresqlの導入

gradleに依存モジュールを設定

```
   compile("org.postgresql:postgresql:9.4-1202-jdbc42")
```

postgresqlはvagrantで立ち上げようとしたので、ググってこちらから設定ファイルを入手
[PgBox - easy postgresql server get up and go](http://www.pgdevbox.com/)

```
curl http://www.pgdevbox.com/Vagrantfile -o Vagrantfile
vagrant up
```

## doma2の導入

gradleに依存モジュールを設定

```
   compile("org.seasar.doma:doma:2.0.1")
```
