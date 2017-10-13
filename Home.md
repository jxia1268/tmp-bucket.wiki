[開発] TomcatでJTAでサーバ起動エラー
tag.
Tomcat LifecycleException TomcatInstrumentableClassLoader Spring ClassNotFoundException JTA

■ 事象
Tomcat起動でエラーになる
10 13, 2017 5:46:13 午後 org.apache.catalina.loader.WebappLoader startInternal
重大: LifecycleException 
java.lang.ClassNotFoundException: org.springframework.instrument.classloading.tomcat.TomcatInstrumentableClassLoader
	at java.net.URLClassLoader.findClass(Unknown Source)
	at java.lang.ClassLoader.loadClass(Unknown Source)

■ 対処
http://central.maven.org/maven2/org/springframework/spring-instrument-tomcat/3.0.4.RELEASE/spring-instrument-tomcat-3.0.4.RELEASE.jar
から、
spring-instrument-tomcat-3.0.4.RELEASE.jar
を取得して、
C:\Program Files\Apache Software Foundation\Tomcat 8.5\lib
に格納する

--------------------------------------------------
20171013
[開発] Tomcatのserver.xmlにListener追加した途端にClassNotFoundException

■ 事象
C:\{workspace}\Servers\Tomcat v8.5 Server at localhost-config\server.xml
に以下を足した途端にClassNotFoundExceptionでTomcatが起動できなくなる
<Listener className="com.atomikos.tomcat.AtomikosLifecycleListener"/>

■ 対処
以下の jar を Tomcat の lib に追加した >> 解決
対象ライブラリ
persistence-api-1.0.2.jar
jta-1.1.jar
取得先
http://central.maven.org/maven2/javax/transaction/jta/1.1/jta-1.1.jar http://central.maven.org/maven2/javax/persistence/persistence-api/1.0.2/persistence-api-1.0.2.jar 
格納先
C:\Program Files\Apache Software Foundation\Tomcat 8.5\lib

□ ログ
重大: The required Server component failed to start so Tomcat is unable to start.
org.apache.catalina.LifecycleException: Failed to start component [StandardServer[8005]]
　　at org.apache.catalina.util.LifecycleBase.start(LifecycleBase.java:167)
Caused by: java.lang.NoClassDefFoundError: javax/transaction/TransactionManager
　　at java.lang.ClassLoader.defineClass1(Native Method)
Caused by: java.lang.ClassNotFoundException: javax.transaction.TransactionManager
　　at java.net.URLClassLoader.findClass(Unknown Source)

■ 参考
Webapps (version 3.7.4) cannot be deployed after installation due to NoSuchMethodError, Zoltán Farkas - 2016-02-12
https://sourceforge.net/p/guse/discussion/1672628/thread/4aa465ec/

--------------------------------------------------
[開発] TomcatとAtomikosでJTA

tag. 
Tomcat JTA Atomikos TransactionsEssentials ExtremeTransactions jar server context DB lookup UserTransaction UserTransactionManager ConnectionFactory

■ そもそも
ATOMIKOSには大きく2製品ある－ TransactionsEssentials と ExtremeTransactions
TransactionsEssentials >> 無償
ExtremeTransactions >> 有償

□ TransactionsEssentials
https://www.atomikos.com/Main/TransactionsEssentials
ランセンスは、Apache license, second version
本製品を使用したアプリソース公開義務なし
https://www.atomikos.com/Main/FrequentlyAskedQuestions#A_1.2._Is_the_40open_source_41_license_viral_63
Download Here
https://github.com/atomikos/transactions-essentials/archive/master.zip

□ ExtremeTransactions
https://www.atomikos.com/Main/ExtremeTransactions
ミッションクリティカルをサポートし、クラウド環境やビルドインのサーバにも対応する。性能も最適化されるそう
1500 ～ 14500 €/year

■ 方法 － まだ成功していない

1
AtomikosのjarをTomcatに移植
transactions.jar
transactions-api.jar
transactions-jta.jar
transactions-jdbc.jar
atomikos-util.jar
jta.jar － 発見ならず
atomikos-integration-extension-3.7.1-20120529.jar
atomikos-integration-extension-3.7.2.jar
を、TOMCAT_HOME/lib に配置する。
このjarは、以下を包含する
- 'AtomikosLifecycleListener.java'
- 'EnhancedTomcatAtomikosBeanFactory.java'
- 'pom.xml'
- 'patch-README.txt'　　
# atomikos-integration-extension-{version}-patch.zipの方はソースコードなので一旦放置

2
server.xmlを編集する
リスナをTomcatに足す
TOMCAT_HOME/conf/server.xmlの最後に以下の定義を追記する
# STS/Eclipse上でTomcat(build-in Tomcat)動かす場合は、
# C:\{workspace}\Servers\Tomcat v8.5 Server at localhost-config\server.xml
<'Listener className="com.atomikos.tomcat.AtomikosLifecycleListener" />

3
TOMCAT_HOME/conf/context.xmlを編集する
# STS/Eclipse上でTomcat(build-in Tomcat)動かす場合は、
# C:\{workspace}\Servers\Tomcat v8.5 Server at localhost-config\context.xml

まず、以下の一文が冒頭にあること
<'WatchedResource>WEB-INF/web.xml<'/WatchedResource>
その後に、UserTransactionFactoryとUserTransactionManagerの定義を追記する
<'!-- Atomikos Support for the Tomcat server - register Atomikos as java:comp/UserTransaction -->
<'Transaction factory="com.atomikos.icatch.jta.UserTransactionFactory" />
<'!-- Also register Atomikos TransactionManager as java:comp/env/TransactionManager -->
<'Resource name="TransactionManager"
　　　　  auth="Container"
　　　　  type="com.atomikos.icatch.jta.UserTransactionManager"
　　　　  factory="org.apache.naming.factory.BeanFactory" />

クラスロードも定義し－要否不明..
<'!-- Spring LoadTimeWeaver Support for the Tomcat server. -->
<'Loader loaderClass="org.springframework.instrument.classloading.tomcat.TomcatInstrumentableClassLoader"
　　　　useSystemClassLoaderAsParent="false"/>

DBなりJMSなりリソースを定義
<'Resource name="jdbc/MyDb"
　　　　auth="Container"
　　　　type="com.atomikos.jdbc.AtomikosDataSourceBean"
　　　　factory="com.atomikos.tomcat.EnhancedTomcatAtomikosBeanFactory"
　　　　uniqueResourceName="MyDb_Resource"
　　　　maxPoolSize="8"
　　　　xaDataSourceClassName="org.apache.derby.jdbc.ClientXADataSource"
　　　　xaProperties.databaseName="MyDb"           
　　　　xaProperties.connectionAttributes="serverName=localhost;portNumber=1527;user=USER;password=PASSWORD;create=true"/>

<'Resource name="jms/ConnectionFactory"
　　　　auth="Container"
　　　　type="com.atomikos.jms.AtomikosConnectionFactoryBean"
　　　　factory="com.atomikos.tomcat.EnhancedTomcatAtomikosBeanFactory"
　　　　uniqueResourceName="ConnectionFactory_Resource"
　　　　xaConnectionFactoryClassName="org.apache.activemq.ActiveMQXAConnectionFactory"
　　　　xaProperties.brokerURL="tcp://localhost:61616?daemon=true"/>


yet- If you want to use Atomikos, the XA-datasource must be configured just like you configure any other JTA/XA connection. There is a forum entry describing an example.
http://fogbugz.atomikos.com/default.asp?community.6.2158.4
yet- There is an example you can download to understand the Atomikos-Tomcat configuration.
https://www.atomikos.com/Documentation/Tomcat7Integration35#Example_application
yet- HOWTO: make distributed transactions work in Tomcat, 06 Dec 2016
https://www.atomikos.com/Blog/HOWTOMakeDistributedTransactionsWorkInTomcat
yet- Spring JTA multiple resource transactions in Tomcat with Atomikos example, 2015年03月18日
http://blog.csdn.net/cnhome/article/details/44429917
yet- Correctly setting up JTA Transaction Manager in Tomcat Server with Atomikos, Apr 12 '13
https://stackoverflow.com/questions/15637921/correctly-setting-up-jta-transaction-manager-in-tomcat-server-with-atomikos
8. トランザクション管理 (Ver 1.2.7)
http://www.andore.com/money/trans/spring_ref_p9_ja.html
Spring JTA multiple resource transactions in Tomcat with Atomikos example
http://www.byteslounge.com/tutorials/spring-jta-multiple-resource-transactions-in-tomcat-with-atomikos-example



ref.
Update: Tomcat 7.0.27 Integration with Atomikos 3.7.1
https://www.atomikos.com/Documentation/Tomcat7Integration35
Atomikos in Tomcat 8, how to configurate JDBC resource with XA in the server.xml to as400?, Sep 7, 2017
https://stackoverflow.com/questions/45922254/atomikos-in-tomcat-8-how-to-configurate-jdbc-resource-with-xa-in-the-server-xml

--------------------------------------------------
20171013
[開発] システムの大分類－基幹系と情報系

基幹系と情報系を統合するのは危険

■ 基幹系
基幹系システム
mission-critical system
ビジネスの根幹を担うシステム
企業の業務内容のうち、業務を遂行するために不可欠なもの
enterprise system
backbone syetem
e.g.
銀行のATMシステム(勘定系とも呼ばれる)、スーパーのPOSシステム

■ 情報系
情報系システム
informational system
業務の効率化・高度化を推進するシステム
コミュニケーションや事務処理の効率化や意思決定の支援などのためのもの
止まってもなんとかなる
e.g.
メールやオフィスソフト、グループウェア、データウェアハウスなど

https://www.graffe.jp/blog/289/

　　
--------------------------------------------------

■ 事象
Tomcatのserver.xmlにAtomikosLifecycleListenerを足したら、CNFEになった － エラー①

■ 対処
UserTransactionManager は transactions-jta.jar にある
C:\Users\{myaccount}\.m2\repository\com\atomikos
からtransactions-jta-4.0.4.jarをコピーしてTOMCAT_HOME/libにペースト

TransactionManagerのCNFEになった
transactions-jta.jar が依存する以下のjarも同様にTomcatに移植 >> 変化なし
transactions-api.jar
transactions.jar
atomikos-util.jar

■ ログ
エラー①
10 13, 2017 11:35:27 午前 org.apache.catalina.startup.Catalina start
重大: The required Server component failed to start so Tomcat is unable to start.
org.apache.catalina.LifecycleException: Failed to start component [StandardServer[8005]]
　　at org.apache.catalina.util.LifecycleBase.start(LifecycleBase.java:167)
Caused by: java.lang.NoClassDefFoundError: com/atomikos/icatch/jta/UserTransactionManager
　　at com.atomikos.tomcat.AtomikosLifecycleListener.lifecycleEvent(AtomikosLifecycleListener.java:19)
Caused by: java.lang.ClassNotFoundException: com.atomikos.icatch.jta.UserTransactionManager
　　at java.net.URLClassLoader.findClass(Unknown Source)

エラー②
重大: The required Server component failed to start so Tomcat is unable to start.
org.apache.catalina.LifecycleException: Failed to start component [StandardServer[8005]]
　　at org.apache.catalina.util.LifecycleBase.start(LifecycleBase.java:167)
Caused by: java.lang.NoClassDefFoundError: javax/transaction/TransactionManager
　　at java.lang.ClassLoader.defineClass1(Native Method)
Caused by: java.lang.ClassNotFoundException: javax.transaction.TransactionManager
　　at java.net.URLClassLoader.findClass(Unknown Source)

■ 参考
findJAR.com
http://www.findjar.com/class/com/atomikos/icatch/jta/UserTransactionManager.html
http://www.findjar.com/jar/com/atomikos/transactions-jta/3.2.3/transactions-jta-3.2.3.jar.html

--------------------------------------------------
20171012
■ 事象
ServiceException: Unable to create requested service [org.hibernate.engine.transaction.jta.platform.spi.JtaPlatform]

■ 対処
atomikos-integration-extension-3.7.2.jar を TOMCAT_HOME/lib に配置

■ 結果
JtaPlatformInaccessibleException: Unable to access TransactionManager or UserTransaction to make physical transaction delegate
 
■ ログ

対処前：
10 12, 2017 5:40:22 午後 org.apache.catalina.core.StandardContext listenerStart
重大: クラス [org.springframework.web.context.ContextLoaderListener] のリスナインスタンスにコンテキスト初期化イベントを送信中の例外です
org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'txTestRepository': Invocation of init method failed; nested exception is org.hibernate.service.spi.ServiceException: Unable to create requested service [org.hibernate.engine.transaction.jta.platform.spi.JtaPlatform]
　　at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.initializeBean(AbstractAutowireCapableBeanFactory.java:1589)

対処後：
10 13, 2017 11:18:47 午前 org.apache.catalina.core.StandardContext listenerStart
重大: クラス [org.springframework.web.context.ContextLoaderListener] のリスナインスタンスにコンテキスト初期化イベントを送信中の例外です
org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'txTestRepository': Invocation of init method failed; nested exception is org.hibernate.resource.transaction.backend.jta.internal.JtaPlatformInaccessibleException: Unable to access TransactionManager or UserTransaction to make physical transaction delegate
　　at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.initializeBean(AbstractAutowireCapableBeanFactory.java:1589)


--------------------------------------------------
20171013

[開発] TomcatとJOTMでJTA

tag. Tomcat JOTM JTA Transaction DataSource DB GlobalNamingResources driver UserTransaction lookup

■ お題
TomcatとJOTMでJTAを実現せよ

■ 方法 － JTAの実装ライブラリにJOTMを採用する場合 (Tomcat 5.5.9, JOTM 2.0.8)
参照したのは2004年以前の記事

1 JOTMをインストールする
　　JOTMのjarをダウンロードして、Tomcatのlibに配置する
　　DB接続に使用するJDBCドライバのライブラリも同じTomcatのlicに配置する

2 サーバにDB接続の設定を足す
　　server.xmlのGlobalNamingResourcesにDB接続情報を定義する
    <'!-- Editable user database that can also be used by
         UserDatabaseRealm to authenticate users -->
    <'Resource name="jdbc/oracle" 
        auth="Container" 
        type="javax.sql.DataSource"
　　　　<'!-- JOTM の factory を使用するので注意が必要です -->
        factory="org.objectweb.jndi.DataSourceFactory" 
        <'!-- 以下は、一般的な DB の設定です。 -->
        driverClassName="oracle.jdbc.driver.OracleDriver"
        url="jdbc:oracle:thin:@localhost:1521:test"
        username="test"
        password="test-password"
    />
　　
3 サーバにトランザクション管理の設定を足す
　　server.xmlのGlobalNamingResourcesにUserTransaction情報を定義する
    <'!-- JOTM で JTA を使用するための設定 -->
    <'Resource auth="Container" 
        description="" 
        name="UserTransaction" 
        type="javax.transaction.UserTransaction" 
        factory="org.objectweb.jotm.UserTransactionFactory" 
        jotm.timeout="60"/> 
　　　　
3 DBとトランザクション管理のリソースをアプリに紐づける
　　server.xmlで各リソースをリンクさせる
　　<'!-- リソースリンクを設定する -->
　　<'Context path="/test" docBase="test.war">
　　　　<'ResourceLink global="jdbc/oracle" name="jdbc/oracle" type="javax.sql.DataSource"/>
　　　　<'ResourceLink global="UserTransaction" name="UserTransaction"/>
　　<'/Context>

4 アプリ側でリソースの取得を実装する
　　Context ctx;
　　DataSource ds = null;
　　UserTransaction utx = null;
　　try {
　　　　ctx = new InitialContext();
　　　　// データソースの取得
　　　　ds = (DataSource)ctx.lookup("java:comp/env/jdbc/oracle");
　　　　// トランザクションの取得
　　　　utx = (UserTransaction)ctx.lookup("java:comp/UserTransaction");
　　} catch (NamingException e) {
　　　　throw e;
　　}
　　Connection conn = null;
　　try {
　　　　// トランザクションの開始。
　　　　utx.begin();
　　　　// DB 接続の取得
　　　　conn = ds.getConnection();
　　　　Statement stmt = conn.createStatement();
　　　　stmt.executeUpdate("insert into hoge values (1, 'HOGE')");
　　　　stmt.executeUpdate("insert into hoge values (2, 'HUGA')");
　　　　// COMMIT
　　　　utx.commit();
　　} catch (Exception e) {
　　　　// ROLLBACK
　　　　utx.rollback();
　　　　throw e;
　　} finally {
　　　　if (conn != null) {
　　　　　　try {
　　　　　　　　conn.close();
　　　　　　} catch (SQLException e) {
　　　　　　}
　　　　}
　　}

ref.
Tomcat で JTA を使用する
http://himtodo.fc2web.com/java/tomcatJTA.html

