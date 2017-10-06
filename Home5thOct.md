--------------------------------------------------
--------------------------------------------------
--------------------------------------------------
20171006
tag: eclipse STS dropins plug GEF ER UML Amateras

■ お題
クラス図やER図を自動生成したい

■ 方法
GEFをダウンロードして展開し、
https://github.com/eclipse/gef/releases
https://github.com/eclipse/gef/archive/R5_0_0.zip
gef-R5_0_0.zip
展開した「gef-R5_0_0」をeclipseのdropinsに移す
C:\sts-bundle\sts-3.9.0.RELEASE\dropins

アマテラスをダウンロードして展開し、
http://sourceforge.jp/projects/amateras/downloads/56447/AmaterasUML_1.3.4.zip/
https://ja.osdn.net/projects/amateras/downloads/56181/net.java.amateras.db_1.0.9.jar/
展開したものをeclipseのdropinsに移す
C:\sts-bundle\sts-3.9.0.RELEASE\dropins
※ jar ファイルを dropins に直格納すること

eclipseを再起動
コマンドプロンプトに以下を打ち込んで再起動する
C:\sts-bundle\sts-3.9.0.RELEASE\STS.exe -clean

■ 確認
STS > Help > Install New Software > What is already installed? > Plug-ins
CTRL + F で gef ないし amateras を検索し、以下がhitすればOK
Eclipse GEF (MVC) -- もともと入ってた疑惑あり..
Project Amateras

■ 使用
STS > Package Explorer > {project} > New > Other > AmaterasUML > クラス図
で、任意のクラスをD&Dする

■ 参考
AmaterasUML
http://amateras.osdn.jp/cgi-bin/fswiki/wiki.cgi?page=AmaterasUML
プラグインを手動でインストール
https://www.javadrive.jp/eclipse3/plugin/index1.html
GEF
http://download.eclipse.org/tools/gef/updates/releases/
amateras-modeler
https://github.com/takezoe/amateras-modeler
AmaterasERD
http://amateras.osdn.jp/cgi-bin/fswiki/wiki.cgi?page=AmaterasERD

--------------------------------------------------
20171006 - closed
tag: Activiti REST 

■ お題
REST で Activiti の新規ユーザを登録する

■ 方法
まずはダウンロード
Activiti Source Code Download (Activiti-activiti-6.0.0.zip)
https://github.com/Activiti/Activiti/archive/activiti-6.0.0.zip
# ビルド済みのwarでやる場合：
# コンテキストパスなどが自分でビルドする場合(上記のzipでやる場合)と異なるので要注意
# Activiti Download (activiti-6.0.0.zip)
# https://github.com/Activiti/Activiti/releases/download/activiti-6.0.0/activiti-6.0.0.zip

STS に import
Activiti-activiti-6.0.0.zip を解凍
STS > Package Explorer > import > Maven > Existing Maven Projects > 上記の回答したフォルダのルートを指定
全選択して Finish を押下

サーバにデプロイして起動
STS > Servers > Pivotal > Context Menu > Add and Remove... > activiti-webapp-rest2 を選択して Add
STS > Servers > Pivotal > Context Menu > Start

Chrome に Advanced REST Client をインストールして起動

要求の送信
Request URL: http://localhost:8081/activiti-webapp-rest2/service/identity/users
Method: POST
Raw headers:
authorization: Basic a2VybWl0Omtlcm1pdA==
Content-Type: application/json
Accept: application/json
Raw payload:
{
  "id":"tijs",
  "firstName":"Tijs",
  "lastName":"Barrez",
  "email":"no-reply@alfresco.org",
  "password":"pass123"
}
# 8081 : STS > Package Explorer > Servers > Pivotal > catalina.properties > nio.http.port 参照
# activiti-webapp-rest2 : Activiti-activiti-6.0.0\modules\activiti-webapp-rest2\pom.xml > artifactId 参照
# activiti-webapp-rest2\pom.xml : STS > Search > File > 対ワークスペース全体で「<packaging>war</packaging>」 検索
# identity/users : Activiti User Guide ないし、 UserCollectionResource#createUser 参照
# POST : Create a user, Activiti User Guide 参照
# authorization : 「Basic 認証 とは」でグーグル
# Content-Type : ActivitiPublicRestApi.AdminEndpointsApi 参照
# Accept : ActivitiPublicRestApi.AdminEndpointsApi 参照
# Raw payload : Create a user, Activiti User Guide 参照

■ 結果
Response Code : 201
Raw : {"id":"tijs","firstName":"Tijs","lastName":"Barrez","url":"http://localhost:8081/activiti-webapp-rest2/service/identity/users/tijs","email":"no-reply@alfresco.org","pictureUrl":null,"password":"pass123"}

■ 参考
Create a user, Activiti User Guide, v6.0.0
https://www.activiti.org/userguide/index.html?_ga=2.257356418.843444075.1507187930-1788343053.1507187930#_create_a_user
AdminEndpointsApi
https://github.com/Alfresco/alfresco-js-api/blob/master/src/alfresco-activiti-rest-api/docs/AdminEndpointsApi.md


--------------------------------------------------
20171006 - closed
tag: netstat tasklist Pivotal Server STS port

■ 事象：
STS で Pivotal Server にアプリをデプロイしようとして、ポートが他に占領されてるとなる
'Starting Pivotal tc Server Developer Edition v.3.2' has encountered a problem.
Port 8080 required by Pivotal tc Server Developer Edition v3.2 is already in use. 

■ 対処
サーバのプロパティで8080を8081に変更
STS > Package Explorer > Servers > Pivotal tc Server Developer Edition v3.2 > catalina.properties
nio.http.port=8081
#nio.http.port=8080
サーバのデプロイメントディレクトリをクリーン
STS > Servers > Pivotal tc Server Deceloper Edition v3.2 > context menu > Clean tc Server Work Directory
全アプリをremoveしてServerをCleanして再度アプリをaddして起動して8081をポートにブラウザからアクセス

□ 詳細
コマンドプロンプト > netstat -oan
TCP         127.0.0.1:50707        127.0.0.1:8080         ESTABLISHED     5188
コマンドプロンプト > tasklist
svchost.exe                   5188 Services                   0     19,232 K
確かに使用されているぽい
コマンドプロンプト > tasklist /svc
svchost.exe                   5188 DoSvc
コマンドプロンプト > netstat -ao | find "8080"
TCP         0.0.0.0:8080           btmasuyamah01:0        LISTENING       3780

ref.
打越浩幸, netstatでリッスンしているプロセスを特定する, atmarkit, 2004年11月27日
http://www.atmarkit.co.jp/ait/articles/0207/30/news002.html
Configuration Files and Templates, Pivotal Documentation
https://tcserver.docs.pivotal.io/docs-tcserver/topics/manual.html
Spring Tool Suite - Port 8080 required by Pivotal tc Server Developer Edition v3.0 is already in use
https://stackoverflow.com/questions/27174981/spring-tool-suite-port-8080-required-by-pivotal-tc-server-developer-edition-v3

□ ログ
Port 8080 required by Pivotal tc Server Developer Edition v3.2 is already in use. The server may already be running in another process, or a system process may be using the port. To start this server you will need to stop the other process or change the port number(s).

--------------------------------------------------
20171005 - closed
tag: activiti BPM activiti-app user NPE IllegalArgumentException security Spring Java

■ 事象：
新規作成したユーザでログインできない

■ 原因：
登録時にメアドを入れなかった為。→全項目を入れてユーザ登録するのが無難

■ 背景：
登録時はフォーカスを当てない限りNULLチェックしていない。
なので、一見すると登録は成功する。
だが、ログイン時に値が譲渡されずNPEになる。
エラーメッセージは出ない。
サーバログで確認できる

□ 詳細：
IdmUsersResource#createNewUser(@RequestBody CreateUserRepresentation userRepresentation)で、
userRepresentation.getEmail()を主キーとして登録しようとしているくせに
その前にisBlank/Emptyチェック対象にemailが無い。

■ ログ：
Type Exception Report
メッセージ Cannot pass null or empty values to constructor
説明 The server encountered an unexpected condition that prevented it from fulfilling the request.
java.lang.IllegalArgumentException: Cannot pass null or empty values to constructor
　　org.springframework.security.core.userdetails.User.<init>(User.java:100)
　　org.springframework.security.core.userdetails.User.<init>(User.java:73)
　　org.activiti.app.security.ActivitiAppUser.<init>(ActivitiAppUser.java:38)
　　org.activiti.app.security.UserDetailsService.loadByUserId(UserDetailsService.java:119)
　　sun.reflect.GeneratedMethodAccessor534.invoke(Unknown Source)
　　sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
　　java.lang.reflect.Method.invoke(Method.java:498)

--------------------------------------------------
