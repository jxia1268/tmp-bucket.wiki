20171011 

■ お題
Activiti の REST アプリの接続先DBをデフォルトのH2からPostgreSQLに変える

■　方法
src_Activiti-activiti-6.0.0.zip (Activiti-activiti-6.0.0) に含まれるプロジェクトで
WARになる(pom.xmlに<'packaging>war<'/packaging>定義がある)のは以下の三つだけ
activiti-admin
activiti-app
activiti-webapp-rest2

名称から推測するにRESTに必要なのは
activiti-webapp-rest2

STSのworkspaceのActivitiプロジェクトを全てcloseし、
activiti-webapp-rest2 だけをダブルクリックで開く
紐づくプロジェクトは動的にopenされる

以下ファイルの設定をH2からPostgreSQLに変える
/activiti-webapp-rest2/src/main/resources/db.properties

AFTER:
db=postgres
jdbc.driver=org.postgresql.Driver
jdbc.url=jdbc:postgresql://127.0.0.1:5432/activiti
jdbc.username=admin
jdbc.password=P@ssword

BEFORE:
db=h2
jdbc.driver=org.h2.Driver
jdbc.url=jdbc:h2:mem:activiti;DB_CLOSE_DELAY=-1
jdbc.username=sa
jdbc.password=

以下ファイルの依存関係を修正
H2 をコメントアウトして PostgreSQLを追記する
/activiti-webapp-rest2/pom.xml
　　<'!-- 
　　<'dependency>
　　  <'groupId>com.h2database<'/groupId>
　　  <'artifactId>h2<'/artifactId>
　　<'/dependency>
　　 -->
	<'!-- https://mvnrepository.com/artifact/org.postgresql/postgresql -->
	<'dependency>
	　　<'groupId>org.postgresql<'/groupId>
	　　<'artifactId>postgresql<'/artifactId>
	　　<'version>42.1.4<'/version>
	　　   <'scope>runtime<'/scope>
	<'/dependency>

  
--------------------------------------------------
20171011
tag. STS Eclipse Database perspective DTP Data Tools Platform

■ お題
STSでDB操作できるようにしたい。

Install the Database Tools Platform (DTP) Plugin.
STS > Help > Install New Software > All Available Site > Database Development

--------------------------------------------------
20171011 - closed

■ 事象
アプリのデプロイで落ちる
org.springframework.data.mapping.PropertyReferenceException: No property update found for type TestEntity!

■ 原因
以下の自分のクラスに任意のメソッドを定義してた為。
public interface TestRepository extends JpaRepository<'TestEntity, String>
実装クラスはSpringが自動生成するが、そのメソッドの生成に失敗するんのだと憶測
メソッドを消して（TxTestRepositoryでの定義メソッド無し）再デプロイしたら成功した

□ ログ
date:2017-10-11 11:33:37	thread:localhost-startStop-1	X-Track:	level:WARN 	logger:o.s.web.context.support.XmlWebApplicationContext	message:Exception encountered during context initialization - cancelling refresh attempt: org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'testRepository': Invocation of init method failed; nested exception is org.springframework.data.mapping.PropertyReferenceException: No property update found for type TxTestEntity!
date:2017-10-11 11:33:37	thread:localhost-startStop-1	X-Track:	level:ERROR	logger:org.springframework.web.context.ContextLoader   	message:Context initialization failed
org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'txTestRepository': Invocation of init method failed; nested exception is org.springframework.data.mapping.PropertyReferenceException: No property update found for type TestEntity!
	at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.initializeBean(AbstractAutowireCapableBeanFactory.java:1589)

--------------------------------------------------
20171011 - closed

tag.
STS Tomcat PostgreSQL ClassNotFoundException driver Could not get JDBC Connection; nested exception is java.sql.SQLException: Cannot load JDBC driver class 'org.postgresql.Driver'

■ 事象
ポスグレ使ったアプリのデプロイでドライバが無いとエラーになる

■ 対処
Could not get JDBC Connection; nested exception is java.sql.SQLException: Cannot load JDBC driver class 'org.postgresql.Driver'
対象のプロジェクトのpom.xmlに以下を追記して諸々を再起動
　　　　<'dependency>
　　　　   <'groupId>org.postgresql<'/groupId>
　　　　   <'artifactId>postgresql<'/artifactId>
　　　　   <'version>${postgresql.version}<'/version>
　　　　   <'scope>runtime<'/scope>
　　　　<'/dependency>

■ 事象
DBの初期化ファイルが無いとエラーになる
org.springframework.jdbc.datasource.init.CannotReadScriptException: Cannot read SQL script from class path resource [database/POSTGRESQL-schema.sql]; nested exception is java.io.FileNotFoundException: class path resource [database/POSTGRESQL-schema.sql] cannot be opened because it does not exist

■ 対処
以下を作成する。空ファイル上等！
/my-project/src/main/resources/database/POSTGRESQL-schema.sql
/my-project/src/main/resources/database/POSTGRESQL-dataload.sql

□ 参考 － サーバにパスを通すやり方：
JDBCドライバは1アプリだけが使うものではないので共有ライブラリにすべき。なんでサーバ配下する
postgresql-42.1.4.jar を、Tomcat/lib配下に格納
C:\Program Files\Apache Software Foundation\Tomcat 8.5\lib\postgresql-42.1.4.jar

□ 参考 － 古典的にパスを通すやり方
Mavenプロジェクトでない場合：
以下からドライバをダウンロードし、
PostgreSQL JDBC Driver
https://jdbc.postgresql.org/download.html
$ java -version が 1.8.0_144 だったので、
PostgreSQL JDBC 4.2 Driver, 42.1.4 (postgresql-42.1.4.jar)をDLし、
以下に格納
C:\Program Files\PostgreSQL\
STS > my-projct > Context Menu > Build Path > Configure Build Path > Libraries > Add External JARs > postgresql-42.1.4.jar > Apply

ref.
とにかくすぐJavaからPostgreSQLに接続を試したい
https://qiita.com/wb773/items/27dc0e77a4c8b035d6fc
Eclipseプロジェクトのビルド・パスへユーザー･ライブラリーを追加する
http://www.hitachi.co.jp/Prod/comp/soft1/cosminexus/useful/tips/100305_eclipse-add-user-library-to-buildpath.html
クラスパスの設定
http://www.hot-surprise.org/IntroEclipse/Operation/N01/3_3.html

□ 参考 ― Javaに応じたJDBCドライバ
To determine JDK/JVM compatibility this following list matches up versions of the JVM with the JDBC specification implemented.
JDK 1.1 - JDBC 1. Note that with the 8.0 release JDBC 1 support has been removed, so look to update your JDK when you update your server.
JDK 1.2, 1.3 - JDBC 2.
JDK 1.3 + J2EE - JDBC 2 EE. This contains additional support for javax.sql classes.
JDK 1.4, 1.5 - JDBC 3. This contains support for SSL and javax.sql, but does not require J2EE as it has been added to the J2SE release.
JDK 6 - JDBC 4.0 Support for JDBC4 methods is not complete, but the majority of methods are implemented.
JDK 7 - JDBC 4.1 Support for JDBC4 methods is not complete, but the majority of methods are implemented.
JDK 8 - JDBC 4.2 Support for JDBC4 methods is not complete, but the majority of methods are implemented.

□ ログ
Cannot load JDBC driver class 'org.postgresql.Driver'
java.lang.ClassNotFoundException: org.postgresql.Driver
date:2017-10-11 09:16:28	thread:localhost-startStop-1	X-Track:	level:ERROR	logger:org.springframework.web.context.ContextLoader   	message:Context initialization failed
org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'org.springframework.jdbc.datasource.init.DataSourceInitializer#0': Invocation of init method failed; nested exception is org.springframework.jdbc.datasource.init.UncategorizedScriptException: Failed to execute database script; nested exception is org.springframework.jdbc.CannotGetJdbcConnectionException: Could not get JDBC Connection; nested exception is java.sql.SQLException: Cannot load JDBC driver class 'org.postgresql.Driver'
10 11, 2017 9:16:28 午前 org.apache.catalina.core.StandardContext listenerStart
重大: クラス [org.springframework.web.context.ContextLoaderListener] のリスナインスタンスにコンテキスト初期化イベントを送信中の例外です
org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'org.springframework.jdbc.datasource.init.DataSourceInitializer#0': Invocation of init method failed; nested exception is org.springframework.jdbc.datasource.init.UncategorizedScriptException: Failed to execute database script; nested exception is org.springframework.jdbc.CannotGetJdbcConnectionException: Could not get JDBC Connection; nested exception is java.sql.SQLException: Cannot load JDBC driver class 'org.postgresql.Driver'
-----
date:2017-10-11 10:31:11	thread:localhost-startStop-1	X-Track:	level:ERROR	logger:org.springframework.web.context.ContextLoader   	message:Context initialization failed
10 11, 2017 9:47:35 午前 org.apache.catalina.core.StandardContext listenerStart
重大: クラス [org.springframework.web.context.ContextLoaderListener] のリスナインスタンスにコンテキスト初期化イベントを送信中の例外です
org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'org.springframework.jdbc.datasource.init.DataSourceInitializer#0': Invocation of init method failed; nested exception is org.springframework.jdbc.datasource.init.CannotReadScriptException: Cannot read SQL script from class path resource [database/POSTGRESQL-schema.sql]; nested exception is java.io.FileNotFoundException: class path resource [database/POSTGRESQL-schema.sql] cannot be opened because it does not exist


--------------------------------------------------
20171011 - closed
tag.
STS Tomcat server unknown version of tomcat was specified

■ 事象
STSのServersビューで新規サーバでTomcatを指定しようとして、
「unknown version of tomcat was specified」となり足止め食らう

■ 原因
New ServerウィザードのTomcat Installation directoryに指定するパスが違う。
C:\Program Files\Apache Software Foundation\Tomcat 8.5\bin
ではなく、
C:\Program Files\Apache Software Foundation\Tomcat 8.5
を指定すべき。

