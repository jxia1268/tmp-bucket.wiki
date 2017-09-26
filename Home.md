***
### [開発] Liferay 埋め込み部品からのhttpsへの遷移に失敗する

application.properties に、こんな↓↓一行を追記すれば良い
server.tomcat.protocol-header=x-forwarded-proto

tag.
x-forwarded-proto liferay http https tomcat Spring Springboot 

ref.
Fixing Mixed Content Warnings in Liferay DXP, October 27, 2016
http://www.xtivia.com/liferay-dxp-fixing-mixed-content-warnings/
Customize Tomcat’s proxy configuration
https://docs.spring.io/spring-boot/docs/current/reference/html/howto-embedded-servlet-containers.html#howto-customize-tomcat-behind-a-proxy-server

***
### [開発][H2] Web ConsoleからDB確認したい
@application.properties
spring.datasource.url=jdbc:h2:file:/etc/hoge/h2/db;DB_CLOSE_ON_EXIT=FALSE;AUTO_RECONNECT=TRUE
spring.datasource.username=userid
spring.datasource.password=password
spring.h2.console.enabled=true
spring.h2.console.path=/h2_console
spring.h2.console.settings.web-allow-others=true

@WebBrowser
https://www.hogehoge.com/hoge/h2_console/
Generic H2 (Embedded)
org.h2.Driver
jdbc:h2:file:/etc/hoge/h2
userid
password
>> Connect

log.
$ java -cp h2-1.4.196.jar org.h2.tools.Server -webAllowOthers -tcpAllowOthers

/etc/{app-name}/h2 # java -cp h2-1.4.196.jar org.h2.tools.Server -webAllowOthers -tcpAllowOthers
TCP server running at tcp://{remote-server-ip}:9092 (others can connect)
PG server running at pg://{remote-server-ip}:5435 (only local connections)
Web Console server running at http://{remote-server-ip}:8082 (others can connect)
Failed to start a browser to open the URL http://{remote-server-ip}:8082: Browser detection failed and system property h2.browser not set

$ java -cp h2*.jar org.h2.tools.Server -baseDir /etc/{app-name}/h2 -tcpAllowOthers -webAllowOthers

/etc/{app-name}/h2 # java -cp h2*.jar org.h2.tools.Server -baseDir /etc/{app-name}/h2 -tcpAllowOthers -webAllowOthers
TCP server running at tcp://{remote-server-ip}:38441 (others can connect)
PG server running at pg://{remote-server-ip}:33141 (only local connections)
The Web Console server could not be started. Possible cause: another server is already running at http://{remote-server-ip}:8082
Failed to start a browser to open the URL http://{remote-server-ip}:8082: Browser detection failed and system property h2.browser not set
Exception in thread "main" org.h2.jdbc.JdbcSQLException: Exception opening port "8082" (port may be in use), cause: "java.net.BindException: Address in use (Bind failed)" [90061-19
6]
        at org.h2.message.DbException.getJdbcSQLException(DbException.java:345)
        at org.h2.message.DbException.get(DbException.java:168)
        at org.h2.util.NetUtils.createServerSocketTry(NetUtils.java:180)
        at org.h2.util.NetUtils.createServerSocket(NetUtils.java:146)
        at org.h2.server.web.WebServer.start(WebServer.java:342)
        at org.h2.tools.Server.start(Server.java:484)
        at org.h2.tools.Server.runTool(Server.java:323)
        at org.h2.tools.Server.main(Server.java:118)
Caused by: java.net.BindException: Address in use (Bind failed)
        at java.net.PlainSocketImpl.socketBind(Native Method)
        at java.net.AbstractPlainSocketImpl.bind(AbstractPlainSocketImpl.java:387)
        at java.net.ServerSocket.bind(ServerSocket.java:375)
        at java.net.ServerSocket.<init>(ServerSocket.java:237)
        at java.net.ServerSocket.<init>(ServerSocket.java:128)
        at org.h2.util.NetUtils.createServerSocketTry(NetUtils.java:176)
        ... 5 more
/etc/{app-name}/h2 # 

ref.
org.h2.tools.Server
http://atetric.com/atetric/javadoc/com.h2database/h2/1.4.187/src-html/org/h2/tools/Server.html
How to query H2 database, Programming notes
http://winfinit.tumblr.com/post/75821439086/how-to-query-h2-database
H2SQLのバックアップとリストア
http://symfoware.blog68.fc2.com/blog-category-28.html

***
### [開発] BPMN と Activiti

■ BPMNなルール
# Business Process Modeling Notation, BPMN

1 「横長四角形」を書きロール(e.g. 役割・所属部署)で区切り（スイムレーン）
2 タスクを「角丸四角形」を並べ（アクティビティ）
3 「矢印」でつなぎ（シーケンスフロー）
4 開始を「細円」、終了を「太円」につなぐ（開始/終了イベント）

二者択一分岐
5 普通の道に「ヒゲ」を付ける　（デフォルトフロー）
6 普通じゃない道に「小さなひし形」を付ける　（制御フロー）

※ 条件式自体の書き込みは不要
※ 「ヒゲ」や「小さなひし形」にはコメントを付けると可読性向上に有用

※ 全選択分流（AND分岐) や 複数選択分流(OR分岐) は避け、 単一選択(XOR分岐)のみにするのが好ましい。(図の煩雑化回避の為)

ref.
BPMN 超入門
https://www.questetra.com/ja/features/modeling/bpmn-introduction/

【今日から始める】BPMNモデリングの3つのポイント
https://kashika.biz/bpmn-1/

オープンソースのワークフローエンジン「Activiti」入門
https://codezine.jp/article/detail/7251

Activiti BPMN 2.0 Platform
https://www.activiti.org/


***
### [開発] BootstrapなkeywordsというかJavaScriptというかjQuery
Masonry
affix
scrollspy
tab

ref.
Bootstrap3日本語リファレンス
http://bootstrap3.cyberlab.info/javascript/

***
### [開発] Masonryで動的なタイル画面を作りたい

大きさの異なる複数のブロックを隙間無くタイル状(レンガ状)に自動整列してくれる素敵な輩、
Masonry
Cascading grid layout library
https://masonry.desandro.com/
MIT License

CDN
<script src="https://unpkg.com/masonry-layout@4/dist/masonry.pkgd.min.js"></script>
<!-- or -->
<script src="https://unpkg.com/masonry-layout@4/dist/masonry.pkgd.js"></script>

// Quick Sample // －－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－
<'!DOCTYPE html>
<'html lang="ja">
<'head>
　　<'meta http-equiv="Content-Type" content="text/html; charset=utf-8">
　　<'title>ページタイトル(ブラウザタブに表示されるもの)<'/title>

　　<'!-- ▼ CDN経由でMasonry読み込み(required) -->
　　<'script src="https://unpkg.com/masonry-layout@4/dist/masonry.pkgd.min.js"><'/script>

　　<'style type="text/css">
　　* {
　　　　font-family: "Meiryo UI";
　　　　color: #555;
　　　　border: 1px solid silver; /* */
　　}
　　html, body{
　　　　width:100%;
　　　　height:100%;
　　}
　　.grid-item { 
　　　　width: 200px; 
　　}

　　<'/style>
<'/head>
<'body>


　　<'!-- ▼ タイル表示される要素を入れる箱(隙間なく整列させたいボックス群を囲むブロック) (required) -->
　　<'div class="grid" data-masonry='{ "itemSelector": ".grid-item", "columnWidth": 10 }'>
　　　　<'div class="grid-item">ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお<'/div>
　　　　<'div class="grid-item">ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお 
　　　　　　　　　　　　　　　　　　　   かかかかかかかかかか きききききききききき くくくくくくくくくく けけけけけけけけけけ ここここここここここここ
　　　　　　　　　　　　　　　　　　　   ささささささささささ しししししししししし すすすすすすすすすす せせせせせせせせせせ そそそそそそそそそそ
　　　　<'/div>
　　　　<'div class="grid-item">ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお<'/div>
　　　　<'div class="grid-item">ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお<'/div>
　　　　<'div class="grid-item">ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお 
　　　　　　　　　　　　　　　　　　   かかかかかかかかかか きききききききききき くくくくくくくくくく けけけけけけけけけけ ここここここここここここ
　　　　　　　　　　　　　　　　　　   ささささささささささ しししししししししし すすすすすすすすすす せせせせせせせせせせ そそそそそそそそそそ
　　　　<'/div>
　　　　<'div class="grid-item">ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお<'/div>
　　　　<'div class="grid-item">ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお<'/div>
　　　　<'div class="grid-item">ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお<'/div>
　　　　<'div class="grid-item">ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお<'/div>
　　　　<'div class="grid-item">ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお<'/div>
　　　　<'div class="grid-item">ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお 
　　　　　　　　　　　　　　　　　　   かかかかかかかかかか きききききききききき くくくくくくくくくく けけけけけけけけけけ ここここここここここここ
　　　　　　　　　　　　　　　　　　   ささささささささささ しししししししししし すすすすすすすすすす せせせせせせせせせせ そそそそそそそそそそ
　　　　<'/div>
　　　　<'div class="grid-item">ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお<'/div>
　　　　<'div class="grid-item">ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお<'/div>
　　　　<'div class="grid-item">ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお<'/div>
　　　　<'div class="grid-item">ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお 
　　　　　　　　　　　　　　　　　　   かかかかかかかかかか きききききききききき くくくくくくくくくく けけけけけけけけけけ ここここここここここここ
　　　　　　　　　　　　　　　　　　   ささささささささささ しししししししししし すすすすすすすすすす せせせせせせせせせせ そそそそそそそそそそ
　　　　<'/div>
　　　　<'div class="grid-item">ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお<'/div>
　　　　<'div class="grid-item">ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお<'/div>
　　　　<'div class="grid-item">ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお ああああああああああ いいいいいいいいいい うううううううううう ええええええええええ おおおおおおおおおお<'/div>
　　<'/div>
　　<'!-- ▲ タイル表示される要素を入れる箱(隙間なく整列させたいボックス群を囲むブロック) (required) -->


<'/body>
<'/html>
// －－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－－ // Quick Sample


ref.
Masonryの使い方：サイズの異なるBOXをタイル状に整列
https://allabout.co.jp/gm/gc/402549/

***
### [開発] Java再入門 2017
ドットインストールから見出しだけ抽出

01 Javaを使ってみる
概要
公式サイト
必要となる知識
レッスンにおける環境
OpenJDKのインストール

02 Javaが動作する原理を理解しよう
Javaが動作する原理
JDK
JRE, JVM

03 はじめてのJavaプログラム
MyApp.java
コンパイル
実行
コメントの書き方

04 変数を使ってみる
変数の宣言
値の代入
動作確認

05 さまざまなデータ型を使ってみる
文字
整数
浮動小数点数
文字列
特殊文字

06 データの演算をしてみる
数値の演算
文字列の連結

07 データ型の変換をしてみる
キャスト
動作確認

08 ifで条件分岐をしてみる
if ... else if ... else ...
比較演算子
論理演算子
条件演算子

09 switchで条件分岐をしてみる
switch

10 whileで繰り返し処理をしてみる
while
do ... while

11 forで繰り返し処理をしてみる
for
break
continue

12 配列を使ってみる
配列の宣言
要素へのアクセス

13 配列の要素を操作してみる
forとの組み合わせ
length

14 データ型とメモリの関係を理解する
基本データ型
参照型
メモリの使い方

15 基本データ型と参照型を理解する
挙動の違い
文字列型に関する注意事項

16 メソッドを使ってみる
メソッドの作り方
メソッドの使い方

17 メソッドをオーバーロードしてみる
変数の有効範囲
メソッドのオーバーロード

18 クラスを使ってみる
クラスの作り方
インスタンスの作り方
動作確認

19 コンストラクタを使ってみる
コンストラクタ
コンストラクタのオーバーロード
this()

20 クラスを継承してみる
クラスの継承
super()
メソッドのオーバーライド
アノテーション

21 パッケージとアクセス権を理解する
パッケージ
アクセス修飾子

22 パッケージを使ってみる
パッケージへの分類

23 パッケージをコンパイルしてみる
import
コンパイル
実行

24 getter､setterを使ってみる
getter
setter

25 static修飾子を使ってみる
static修飾子
クラス変数
クラス・メソッド

26 イニシャライザを使ってみる
staticイニシャライザ
インスタンスイニシャライザ

27 final修飾子を使ってみる
final修飾子

28 抽象クラスを使ってみる
抽象クラス
抽象メソッド

29 インターフェースを作ってる
インターフェースの作り方
インターフェースの使い方

30 列挙型を作ってみる
列挙型の作り方
列挙型の使い方

31 例外処理を扱ってみる
例外処理
try ... catch ... finally ...
動作確認

32 ラッパークラスを使ってみる
ラッパークラス
相互変換の方法

33 ジェネリクスを使ってみる
ジェネリクス
動作確認

34 スレッド処理を実装してみる
スレッドの作り方
スレッドの実行方法
Runnableインターフェース

35 無名クラス､ラムダ式を使ってみる
無名クラス
関数型インターフェース
ラムダ式

36 Stringクラスを使ってみる
Stringクラスのメソッド
文字列の比較

37 printfメソッドを使ってみる
printf()
String.format()

38 Math､Randomクラスを使ってみる
Mathクラス
Randomクラス

39 ArrayListを使ってみる
ArrayList
LinkedList

40 HashSetを使ってみる
HashSet
TreeSet
LinkedHashSet

41 HashMapを使ってみる
HashMap
TreeMap
LinkedHashMap

42 Stream APIを使ってみる
stream()
filter()
map()
forEach()

43 LocalDateTimeクラスを使ってみる
LocalDateTimeクラス

ref.
http://dotinstall.com/lessons/basic_java_v2

***
### [開発] Movenのpomを美しく書きたい
まずは順番。ご本家以上に極めているとこなど無いと盲信して猛進したいところだけど、、

<'project xmlns="http://maven.apache.org/POM/4.0.0"
　　xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
　　xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
　　<'modelVersion>4.0.0<'/modelVersion>

　　<'groupId>...<'/groupId>
　　<'artifactId>...<'/artifactId>
　　<'version>...<'/version>
　　<'packaging>...<'/packaging>
　　
　　<'!-- ■依存関係設定 -->
　　<'dependencies>...<'/dependencies>
　　<'parent>...<'/parent>
　　<'dependencyManagement>...<'/dependencyManagement>
　　<'modules>...<'/modules>
　　<'properties>...<'/properties>

　　<'!-- ■ビルド設定 -->
　　<'build>...<'/build>
　　
　　<'!-- ■レポート出力設定 -->
　　<'reporting>...<'/reporting>

　　<'!-- ■プロジェクト情報設定 -->
　　<'name>...<'/name>
　　<'description>...<'/description>
　　<'url>...<'/url>
　　<'inceptionYear>...<'/inceptionYear>
　　<'licenses>...<'/licenses>
　　<'organization>...<'/organization>
　　<'developers>...<'/developers>
　　<'contributors>...<'/contributors>

　　<'!-- ■環境情報設定 -->
　　<'issueManagement>...<'/issueManagement>
　　<'ciManagement>...<'/ciManagement>
　　<'mailingLists>...<'/mailingLists>
　　<'scm>...<'/scm>
　　<'prerequisites>...<'/prerequisites>
　　<'repositories>...<'/repositories>
　　<'pluginRepositories>...<'/pluginRepositories>
　　<'distributionManagement>...<'/distributionManagement>
　　<'profiles>...<'/profiles>
<'/project>

ref.
Maven2、Maven3のPOMの書き方まとめ〜全体概要編〜
http://blog.pepese.com/entry/20130509/1368091668
ご本家 － Apache Maven Project
http://maven.apache.org/pom.html
ポムスキーマ
http://maven.apache.org/xsd/maven-4.0.0.xsd

***
### [開発][H2] リモートのしかもバーチャル上にあるしかも埋め込み式のH2のデータを見たい

tag
H2 frontends client tool database shell web console


■ 候補手段①
SQLでリカバリ用のダンプSQLを取って、それをエディタで見る

-- ダンプ
SCRIPT TO 'backup.sql'
-- リストア
RUNSCRIPT FROM 'backup.sql'


■ 候補手段②
H2に付属しているツールでリカバリ用のダンプSQLを取って、それをエディタで見る
H2のjarファイルをクラスパスに追加
接続情報やダンプするファイル名などはコマンドラインオプションで指定

# ダンプ
$ java -cp h2-1.4.190.jar org.h2.tools.Script -url jdbc:h2:~/.gitbucket/data -user sa -password sa -script backup.sql
# リストア
$ java -cp h2-1.4.190.jar org.h2.tools.RunScript -url jdbc:h2:~/.gitbucket/data -user sa -password sa -script backup.sql

JARを取得してやる場合
$ wget http://repo1.maven.org/maven2/com/h2database/h2/1.4.185/h2-1.4.185.jar -O /tmp/h2.jar
$ java -cp /tmp/h2.jar org.h2.tools.Script -url jdbc:h2:./data -user USER -password PASS -script backup.sql.gz  -options compression gzip
$ mv ./data.mv.db{,backup}
$ java -cp /tmp/h2.jar org.h2.tools.RunScript -url jdbc:h2:./data -user USER -password PASS -script backup.sql.gz  -options compression gzip
cf.
H2 > Jar File > Maven.org
http://www.h2database.com/html/download.html

ファイルがロックされていてアクセスできない場合
ISEが発生する
Caused by: java.lang.IllegalStateException: The file is locked: nio:/etc/myapp/h2/db.mv.db [1.4.196/7]
回避策① コピペしたファイルを使う
$ cd /etc/myapp/h2
$ cp db.mv.db db_tmp4dump.mv.db
$ java -cp h2-1.4.196.jar org.h2.tools.Script -url jdbc:h2:file:/etc/myapp/h2/db_tmp4dump  -user myid -password mypass -script backup_test.sql
cf.
$ java -cp h2*.jar org.h2.tools.Script -url jdbc:h2:file:/etc/myapp/h2/db_tmp4dump  -user myid -password mypass -script backup_test.sql
回避策② ファイルロックをやめる
jdbcを設定しているプロパティで以下のようにFILE_LOCKをオフにする
jdbc:h2:./data/mine;DB_CLOSE_ON_EXIT=TRUE;FILE_LOCK=NO


■ 候補手段③
H2公式のShell Toolでどうにかできる？のか？

$ java -cp /tmp/h2.jar org.h2.tools.Shell -url jdbc:h2:./data -user USER -password PASS

connection details
URL       jdbc:h2:tcp://localhost/~/test1
Driver    org.h2.Driver
User      sa
Password  sa
Connected
Commands are case insensitive; SQL statements end with ';'
help or ?      Display this help
list           Toggle result list mode
maxwidth       Set maximum column width (default is 100)
show           List all tables
describe       Describe a table
quit or exit   Close the connection and exit


■ 候補手段④
H2公式のWeb Consoleでどうにかできる？のか？

java -cp %CuramSDEJ%\drivers\h2.jar org.h2.tools.Server -tcp -web
java -cp %CuramSDEJ%\drivers\h2-1.3.176.jar org.h2.tools.Server -tcp -web
http://localhost:8082/


■ 候補手段⑤
アプリを起動してブラウザから H2 Web Console にアクセスする
@application.properties
spring.h2.console.enabled=true
spring.h2.console.path=/console
@browser
http://localhost:8080/h2_console


ref.
H2のデータをダンプ・リストアする
http://takezoe.hatenablog.com/entry/2015/12/31/194443
H2データベースのダンプ、リストアをする
http://masasuzu.hatenadiary.jp/entry/2015/01/23/H2%E3%83%87%E3%83%BC%E3%82%BF%E3%83%99%E3%83%BC%E3%82%B9%E3%81%AE%E3%83%80%E3%83%B3%E3%83%97%E3%80%81%E3%83%AA%E3%82%B9%E3%83%88%E3%82%A2%E3%82%92%E3%81%99%E3%82%8B
The Shell Tool
http://www.h2database.com/html/tutorial.html#shell_tool
How to use H2 shell
http://opensource-soa.blogspot.jp/2009/03/how-to-use-h2-shell.html
Embedding H2 in an Application, The H2 Console Application
http://www.h2database.com/html/quickstart.html
Starting the H2 Web Console
https://www.ibm.com/support/knowledgecenter/SS8S5A_6.2.0/com.ibm.curam.content.doc/install_DevelopmentEnvironment/c_install_startingh2console.html
Getting started with the H2 database
http://nunobrito1981.blogspot.jp/2017/06/getting-started-with-h2-database.html
How to configure Spring Security to access H2 database console in Spring Boot project
http://javasampleapproach.com/spring-framework/spring-security/configure-spring-security-access-h2-database-console-spring-boot-project
How to use H2 embeded database in spring application, Use H2 in spring boot application
http://shengwangi.blogspot.jp/2016/02/how-to-use-h2-embeded-database-in-spring.html

***
### [開発][Java] POJOの種類

以下に上げる名称の総称がPOJOである。


■ そもそもの超根本概念 ――――――――――――――――――――

Bean:
　　Sun Microsystems社のJavaBeans仕様に準拠した再使用可能なオブジェクト

■ データ層側のBean ――――――――――――――――――――

DTO:
　　Data Transfer Object。データを転送するオブジェクト
　　データは最終的にはDB処理に利用されることが前提とされている。なのでシリアライズ可能も条件
　　→ プロセスまたはネットワークの境界を越えて転送する必要がある集計データの集合に対する単純なオブジェクト
　　→ 性能を考慮してそこそこのカタマリにして転送される
　　→ 乱暴に言うと、１DB更新単位のBean
　　# J2EEパターンでは昔はDTOって呼ばずVOって呼び方がされていたらしい

VO:
　　オブジェクトとしての塊というより、プロパティを基準にしたクラス
　　☆値が不変であること ＝ 値の設定はコンストラクタのみ、セッターなし、値は不変。
　　DDD（domain driven design：ドメイン駆動設計）のデザインパターンとされる

Entity:
　　永続化可能なJavaオブジェクト
　　データストレージの単位の実体 >> DBのテーブル単位として扱われることが多い
　　Entityの１インスタンスがDBのレコードの1行に相当する、というイメージ

■ プレゼン層側のBean ――――――――――――――――――――

Form： 
　　画面上での入力値を保持するクラス

Model： 
　　Springが用意するMapオブジェクトでViewに渡すオブジェクトになる。
　　FormはModelに格納されて画面に渡される


ref.
【JavaBeans】BeanとDTOとEntityとVOとFormの違いって何？
https://yyyank.blogspot.jp/2013/07/javabeansbeandtoentityvoformwhat-is.html
Springで画面の入力値を受け取る
http://qiita.com/NagaokaKenichi/items/ea61420b01d37189d997

***
### 
***
### 
***
### 
***
### 
