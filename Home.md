--------------------------------------------------
[開発] オープンソースな分散トランザクションのライブラリAtomikosを

tag. JTA Java Tomcat OSS Atomikos TransactionsEssentials OSS Spring

JTA をググるとちょくちょく出くわす奴ら：
― Bitronix
― Atomikos
― JOTM
OSSのJTA実装として単独利用できる奴らだ。
TomcatなどJTAを実装していないサーバを利用する時にお世話になるもの
いずれもJTA1.1を実装している
# Java EE 7 の JTA は 1.2

では、どれを使えば良いのか？
違いは何なのか？
面倒なので流行っている奴を選ぶ

as of 2017/10/12
Google: atomikos JTA - 約 30,900 件
Google: jotm JTA - 約 24,800 件
Google: bitronix JTA - 約 14,500 件

結論：
Atomikos - TransactionsEssentials

--------------------------------------------------
[開発] AtomikosでJTAアプリの実装

tag. Spring JTA Atomikos UserTransactionManager ClassNotFoundException pom transactions-jta

■ 事象
UserTransactionManagerでClassNotFoundExceptionになる

■ 背景
Spring Bean定義ファイルに以下のbeanを追記した

	<'bean id="atomikosTransactionManager"  
	      class="com.atomikos.icatch.jta.UserTransactionManager" 
	      init-method="init" destroy-method="close"> 
	   <'property name="forceShutdown" value="false" /> 
	<'/bean>

■ 対処
pom.xmlに以下の依存性を追記する
		<'!-- https://mvnrepository.com/artifact/com.atomikos/transactions-jta -->
		<'dependency>
		    <'groupId>com.atomikos<'/groupId>
		    <'artifactId>transactions-jta<'/artifactId>
		    <'version>4.0.4<'/version>
		<'/dependency>

NOTE:
Not sure if needed - not added yet:
    <'dependency>
      <'groupId>com.atomikos<'/groupId>
      <'artifactId>transactions-hibernate4<'/artifactId>
      <'version>${atomikos.version}<'/version>
      <'scope>runtime<'/scope>
    <'/dependency>
    <'dependency>
      <'groupId>com.atomikos<'/groupId>
      <'artifactId>transactions-jdbc<'/artifactId>
      <'version>${atomikos.version}<'/version>
      <'scope>runtime<'/scope>
    <'/dependency>
	
Not sure if needed - not added yet:
set jars unser tomcat/lib

		
ref.
Transactions JTA » 4.0.4
https://mvnrepository.com/artifact/com.atomikos/transactions-jta/4.0.4
Spring Integration
https://www.atomikos.com/Documentation/SpringIntegration
Tomcat 6 Integration with Atomikos 3.3+
https://www.atomikos.com/Documentation/Tomcat6Integration33

□ ログ
10 12, 2017 3:22:21 午後 org.apache.catalina.core.StandardContext listenerStart
重大: クラス [org.springframework.web.context.ContextLoaderListener] のリスナインスタンスにコンテキスト初期化イベントを送信中の例外です
org.springframework.beans.factory.CannotLoadBeanClassException: Cannot find class [com.atomikos.icatch.jta.UserTransactionManager] for bean with name 'atomikosTransactionManager' defined in class path resource [META-INF/spring/sampleapp-env.xml]; nested exception is java.lang.ClassNotFoundException: com.atomikos.icatch.jta.UserTransactionManager
	at org.springframework.beans.factory.support.AbstractBeanFactory.resolveBeanClass(AbstractBeanFactory.java:1377)


--------------------------------------------------
[開発] Spring で Transaction 管理する為の設定

tag. JTA Java String Transaction Manager DataSource platform bean transactional

条件
PlatformTransactionManager の bean を設定する
実際の用途に応じた実装クラスを指定する
定義場所はhoge-env.xmlが好ましい
bean名はtransactionManagerが望ましい
# デフォルトとされるbean名と同じすることで関連定義を簡略化できる

e.g.
<'bean id="transactionManager"
      class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
    <'property name="dataSource" ref="dataSource" />
    <'property name="rollbackOnCommitFailure" value="true" />
<'/bean>

トランザクション境界をアノテーション(@Transactional)で指定する場合は、
bean定義ファイルに以下の設定を足すこと。
<'tx:annotation-driven />
定義場所はhoge-domain.xmlが好ましい

--------------------

複数リソース(e.g. 複数DB)を同一トランザクションで管理したい場合は、グローバルトランザクションを使用する。
グローバルトランザクションの管理には、org.springframework.transaction.jta.JtaTransactionManagerを使用する。
# WebSphere、Oracle WebLogic ServerでJTAを使う場合、<'tx:jta-transaction-manager/> を指定することで、 アプリケーションサーバ用に拡張されたJtaTransactionManagerが、自動的で設定される。

e.g.
<'bean id="entityManagerFactory"
    class="org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean">
    <'!-- omitted -->
    <'!-- "dataSource"プロパティではなく、"jtaDataSource"プロパティにDIする -->
    <'property name="jtaDataSource" ref="dataSource" />
    <'!-- omitted -->
    <'property name="jpaPropertyMap">
        <'util:map>
            <'!-- omitted -->
            <'!-- 設定可能な値(プラットフォーム)は、 org.hibernate.service.jta.platform.spi.JtaPlatform の実装クラスのFQCN
			主なアプリケーションサーバ向けの実装クラスについては、Hibernateから提供されている。
			-->
            <'entry key="hibernate.transaction.jta.platform"
                value="org.hibernate.service.jta.platform.internal.WeblogicJtaPlatform" />

        <'/util:map>
    <'/property>
<'/bean>

<'!-- アプリケーションがデプロイされているアプリケーションサーバに最適なorg.springframework.transaction.jta.JtaTransactionManagerが、”transactionManager”というidで、bean定義される。 -->
<'tx:jta-transaction-manager /> 

ref.
https://terasolunaorg.github.io/guideline/public_review/ArchitectureInDetail/DataAccessJpa.html

--------------------------------------------------
20171012

[開発] システム跨ぎでトランザクションを管理したいのそもそも論

tag. Java JTA DTP XA JNDI API Transaction 2PC CORBA JOTM

■ お題
システム跨ぎでトランザクションを管理したい

■ 勉強
JTA:
Java Transaction API
Java で トランザクションマネージャ を扱うための各種 API を定義した仕様
トランザクションマネージャとは、
分散トランザクションの管理を行うサービス（ミドルウェア）で、 Java EE サーバーだと EJB コンテナがその役割を担っている。

DTP:
Distributed Transaction Processing
分散トランザクション処理
分散トランザクションについての標準規格
JTA が扱う分散トランザクションも、この DTP に準拠

DTP で登場するソフトウェア
(分散トランザクションに登場するソフトウェア)
リソースマネージャ ＞ トランザクション機能を備えたリソースを管理するソフトウェア。リレーショナルデータベース製品や、メッセージ指向ミドルウェアなど
トランザクションマネージャ ＞ 複数のリソースマネージャを管理し、分散トランザクションを制御するソフトウェア
アプリケーション ＞ トランザクションを利用するソフトウェア

2PC:
2 Phase Commit
分散トランザクションを実現するための具体的なプロトコル
トランザクションのコミットを２回のフェーズに分けて行う
第１フェーズでは、各リソースマネージャに現在のトランザクションがコミット可能かどうかを確認する。
全てのリソースマネージャがコミット可能であると返事をしたら、
第２フェーズとして各リソースマネージャにコミットの指示が飛ぶ。
どれか１つでもコミット不可の返事をしたリソースマネージャが存在した場合は、
全てのリソースマネージャにロールバックの指示が飛ぶことで分散トランザクションでの原子性を担保
cf.
分散トランザクションに挑戦しよう！
http://www.ogis-ri.co.jp/otc/hiroba/technical/DTP/step2/

インターフェース:
DTPでは、大きく以下の２つのインターフェースがある
― TX インターフェース ＞ トランザクションマネージャが、アプリケーションに対して公開するインターフェース。
― XA インターフェース ＞ リソースマネージャが、トランザクションマネージャに対して公開するインターフェース。
JTAでは、以下の３つのインターフェースがある
― javax.transaction.TransactionManager ＞ トランザクションマネージャが、 アプリケーション・サーバー に対して公開するインターフェース
― javax.transaction.UserTransaction ＞ トランザクションマネージャが、 アプリケーション に対して公開するインターフェース
― javax.transaction.xa.XAResource ＞ リソースマネージャが、トランザクションマネージャに対して公開するインターフェース

グローバルトランザクションとローカルトランザクション
― グローバルトランザクション ＞ 分散トランザクションのこと。トランザクションの対象となるリソースマネージャが複数存在するときに利用する。
― ローカルトランザクション ＞ リソースマネージャが提供するトランザクションの API をそのまま利用すること。JDBC なら、 java.sql.Connection の commit() メソッドとかを直接利用することになる。トランザクションの対象となるリソースマネージャが１つしか存在しないときに利用する。

使い方:
JTA を使う ＝ 分散トランザクションを使う ＝ データソースの登録で XA を実装したクラスを指定する

データソースの登録:
コネクションプールの登録
New JDBC Connection Pools
Pool Name ＞ MyConnectionPool
Resource Type ＞ javax.sql.XADataSource
Database Driver Vendor ＞ {any vender - e.g. MySql}
JDBC リソースの登録
New JDBC Resources
JNDI Name ＞ jdbc/myJndiResource
Pool Name ＞ MyConnectionPool

実装:
@Resource(lookup = "jdbc/myJndiResource") // ★データソースを注入
private DataSource ds1;
@Resource
private TransactionSynchronizationRegistry tx;
public void execute() {
        this.insert(this.ds1, "hoge");
        this.insert(this.ds2, "fuga");
        System.out.println("txKey = " + tx.getTransactionKey());
    }
    private void insert(DataSource ds, String value) {
        // ★ TEST_TABLE にレコードを INSERT
        try (Connection con = ds.getConnection();
            PreparedStatement ps = con.prepareStatement("INSERT INTO TEST_TABLE (VALUE) VALUES (?)");
            ) {
            ps.setString(1, value);
            ps.executeUpdate();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
-----
txKey = JavaEETransactionImpl: txId=21 nonXAResource=null jtsTx=com.sun.jts.jta.TransactionImpl@c3161dfc ...]

データベースコネクションが JTA に参加するタイミング:
データベースコネクションが JTA の管理下に置かれるタイミングは、DataSource#getConnection() を実行したタイミング

cf.
CORBA コルバ
Common Object Request Broker Architecture

ref.
JavaEE使い方メモ（JTA）
https://qiita.com/opengl-8080/items/9b9d432e0a10486bc1b4
まずはCORBAの基礎を復習しよう
http://www.atmarkit.co.jp/ait/articles/0103/08/news002.html
Tomcat で JTA を使用する
http://himtodo.fc2web.com/java/tomcatJTA.html

--------------------------------------------------
20171012 - closed

[開発][Java] JTAとJPAが紛らわしい

tag.
Java JTA JTS JPA MyBatis iBatis Hibernate RDB Transaction API Service Persistence

◎ 端的に言うと
JTA は Transaction の話、
JPA は DBアクセス方法 の話

■ JTA
Java Transaction API
J2EEアーキテクチャにトランザクション処理サービスを提供するもの
関連する用語でJTSがある。

□ JTS
Java Transaction Service
JTAをサポートするトランザクションマネージャの実装が指定されている
JTSトランザクションマネージャはJ2EE分散プリケーションでのトランザクション処理を実現させる基本機能を提供する

■ JPA
Java Persistence API
RDB(リレーショナルデータベース)をJavaアプリから操作するための手法
並列する用語として、O/RマッピングのMyBatis(iBatis)やHibernateがある

--------------------------------------------------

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

