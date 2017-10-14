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

