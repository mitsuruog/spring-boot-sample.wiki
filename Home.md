# やったことのメモ

Java素人なんでメモ

## 環境構築InteliJ

Community Editionを入手  

[IntelliJ IDEA — The Most Intelligent Java IDE](https://www.jetbrains.com/idea/)

ついでにDB用に0xDBEを入手  

[0xDBE. Database Tools for Higher Productivity](https://www.jetbrains.com/dbe/)

JAVA_HOMEがないと怒られるので、、、  

[java - Intellij Idea: Importing Gradle project - getting JAVA_HOME not defined yet - Stack Overflow](http://stackoverflow.com/questions/31215452/intellij-idea-importing-gradle-project-getting-java-home-not-defined-yet)

Gradleが見つからないといれるので、Gradleのパスを指定  
```
/usr/local/Cellar/gradle/X.X/libexec
```

[java - IntelliJ cannot find Gradle Home Location - Stack Overflow](http://stackoverflow.com/questions/18495474/intellij-cannot-find-gradle-home-location)

## Spring boot で Hello world

Spring bootの雛形はこちらで入手して、InteliJ上からインポートした  

[Spring Initializr](http://start.spring.io/)

本当はこちらの方がよさそう？？

[Faster Spring Boot with IntelliJ IDEA 14.1 | JetBrains IntelliJ IDEA Blog](http://blog.jetbrains.com/idea/2015/03/develop-spring-boot-applications-more-productively-with-intellij-idea-14-1/)

Hello worldはこちらを参考に。。。

[Getting Started · Building a RESTful Web Service with Spring Boot Actuator](http://spring.io/guides/gs/actuator-service/#scratch)

## Herokuへデプロイ

## postgresqlの導入

gradleに依存モジュールを設定

```
   compile("org.postgresql:postgresql:9.4-1202-jdbc42")
```

postgresqlはvagrantで立ち上げようとしたので、ググってこちらから設定ファイルを入手  

[PgBox - easy postgresql server get up and go](http://www.pgdevbox.com/)

こっちの方が本家postgresql推奨？？

[pg-app-dev-vm/Vagrantfile at master · jackdb/pg-app-dev-vm](https://github.com/jackdb/pg-app-dev-vm/blob/master/Vagrantfile)


```
curl http://www.pgdevbox.com/Vagrantfile -o Vagrantfile
vagrant up
```

## doma2の導入

gradleに依存モジュールを設定

```
   compile("org.seasar.doma:doma:2.0.1")
```