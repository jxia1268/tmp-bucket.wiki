***
### [開発] Apache Maven を install する

JDK and JAVA_HOME - done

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
