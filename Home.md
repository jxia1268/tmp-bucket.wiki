***
### [開発][DB][H2] H2DBの永続化
tag.
Spring H2 DB 永続化 インメモリ

ref.
Spring Boot お勉強　その３　～H2DBの永続化～
http://yosshio0426.hatenadiary.com/entry/2014/07/21/070153
Common application properties
https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#common-application-properties


***
### [開発] getter/setterが煩わしいのでロンボックを入れる

close STS
https://projectlombok.org/download
exe jar
start STS
rebuild project

ref.
Eclipse：lombokインストール手順
http://web-dev.hatenablog.com/entry/eclipse/lombok

***
### [開発] GitBash で GitHub から project を clone する

■ 初期設定
exe GitBash
$ cd /c/myfolder/_git
$ git init
$ git config --global user.name hogehoge
設定値の確認
$ git config --global --list
$ git config user.name

$ git config --global user.name "John Doe"
$ git config --global user.email johndoe@example.com
$ git config --global color.ui auto

設定値の保存先
$HOMEディレクトリ ― C:\Documents and Settings\$USER か C:\Users\$USER
e.g.
C:\Users\Administrator\git
C:\Program Files\Git\etc

ref.
GitHubでユーザ名・パスワード省略（push, pull）
http://qiita.com/azusanakano/items/8dc1d7e384b00239d4d9
特定のGitリポジトリだけAuthorを変更する
http://qiita.com/sasaplus1/items/a12e95aa234139f1f8f7



■ サンプルアプリ
$ git clone git://github.com/SpringSource/spring-mvc-showcase.git
$ cd spring-mvc-showcase
$ mvn tomcat7:run [-Dmaven.tomcat.port=<port no.>] (In case 8080 is busy] 
Access the deployed web application at: http://localhost:8080/spring-mvc-showcase/

$ git clone https://github.com/spring-projects/spring-petclinic.git
$ cd spring-petclinic
$ ./mvnw spring-boot:run

access petclinic here: http://localhost:8080/

note:
fork(フォーク) GitHubの機能の1つで、GitHubにある他の開発者のリポジトリをGitHub上でcloneすること

ref.
https://github.com/spring-projects/spring-petclinic
https://github.com/spring-projects/spring-mvc-showcase
https://github.com/spring-projects/spring-boot/tree/master/spring-boot-samples


***
### [開発] Apache Maven を install する

JDK* and JAVA_HOME
http://www.oracle.com/technetwork/java/javase/downloads/index.html
Java Platform (JDK) 8u144
for 32bit env >> 「x64」ではなく「x86 (jdk-7u75-windows-i586.exeなど)」を選択すること
* Java Development Kit (32 bit)
ref.
WindowsにJDK7をインストールする
http://qiita.com/zonoscript/items/b8999267295bd9e442b1

download
http://maven.apache.org/download.cgi
apache-maven-3.5.0-bin.zip

unzip/save
C:\Program Files\Apache\maven
├bin/boot/conf/lib
└LICENSE/NOTICE/README.txt

Add M2_HOME and MAVEN_HOME
M2_HOME: C:\Program Files\Apache\maven
MAVEN_HOME: C:\Program Files\Apache\maven

Add To PATH: 
%M2_HOME%\bin

Verification
C:\Users\hoge>mvn -version
Apache Maven 3.2.2...
Maven home: C:\Program Files\Apache\maven...
C:\Users\hoge>


ref.
How to install Maven on Windows, By mkyong | November 25, 2009
https://www.mkyong.com/maven/how-to-install-maven-in-windows/


***
### [開発] STS に Git プロジェクトを import する

// SSH鍵設定が出来ていればコレ↓でimportできる
STS v3.9.0 (eclipse v4.7.0)
Package Explorer
Context Menu
Import
Maven > Check out Maven Projects from SCM
SCM URL: git: https://github.com/jxia1268/hoge-project
Finish

// SSH鍵の生成
PuTTY Key Generator
Parameters: Type of key to generate: SSH-2RSA
Actions > Generate
Save C:\_putty\id_rsa.pub -- public key
Save C:\_putty\id_rsa.ppk -- private key

tag.
STS Git eclipse import project 
ref.
gitのプロジェクトをEclipseでインポートする
http://d.hatena.ne.jp/mintsu123/20140303/1393857425
PuTTYで公開鍵認証方式でのSSH接続を行う手順まとめ
http://qiita.com/sugar_15678/items/55cb79d427b9ec21bac2
***
