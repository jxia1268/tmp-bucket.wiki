--------------------------------------------------
[開発] Activiti (v6.0.0) で使用されているテーブル一覧と主要操作でのCRUD

tag. BPMN BPM Activiti CRUD

■ CRUD - ユーザ管理系

新規ユーザ作成
C ACT_ID_USER

新規グループ作成
C ACT_ID_GROUP

グループへのユーザ割当
C ACT_ID_MEMBERSHIP

ユーザログイン
C act_idm_persistent_token

■ CRUD - プロセス定義系

新規モデルの作成
C act_de_model

新規アプリの作成
C act_de_model

アプリへのモデルの紐づけ
C act_de_model_relation
U act_de_model

アプリのパブリッシュ
C ACT_GE_BYTEARRAY
C ACT_RE_DEPLOYMENT
C ACT_RE_PROCDEF
C act_de_model_history
U act_de_model

プロセスの開始
C ACT_RU_EXECUTION
C ACT_RU_TASK
C ACT_RU_IDENTITYLINK
C ACT_RU_VARIABLE
C ACT_HI_PROCINST
C ACT_HI_ACTINST
C ACT_HI_TASKINST
C ACT_HI_VARINST
C ACT_HI_IDENTITYLINK

タスクの終了
U ACT_RU_EXECUTION
D ACT_RU_TASK
C ACT_RU_TASK
U ACT_HI_ACTINST
C ACT_HI_ACTINST
U ACT_HI_TASKINST
C ACT_HI_TASKINST

開始済みプロセスタスクへの担当割当(CLAIM)
U ACT_RU_TASK
U ACT_HI_ACTINST
U ACT_HI_TASKINST

開始済みプロセスタスクへの担当割当(CLAIM)
C ACT_RU_IDENTITYLINK
C ACT_HI_COMMENT
C ACT_HI_IDENTITYLINK

プロセスの完了
C ACT_RU_EXECUTION
C ACT_RU_TASK
C ACT_RU_IDENTITYLINK
C ACT_RU_VARIABLE
U ACT_HI_PROCINST
U ACT_HI_ACTINST
C ACT_HI_ACTINST
U ACT_HI_TASKINST
C ACT_HI_COMMENT
C ACT_HI_IDENTITYLINK


■ テーブル一覧
# 大文字記載はactiviti.*.create.*.sqlに定義のあるもの
# 小文字記載はactiviti.*.create.*.sqlに定義が無いもの

act_de_databasechangelog
act_de_databasechangeloglock
act_de_model
act_de_model_history
act_de_model_relation

act_dmn_databasechangelog
act_dmn_databasechangeloglock
act_dmn_decision_table
act_dmn_deployment
act_dmn_deployment_resource

ACT_EVT_LOG

act_fo_databasechangelog
act_fo_databasechangeloglock
act_fo_form_definition
act_fo_form_deployment
act_fo_form_resource
act_fo_submitted_form

ACT_GE_BYTEARRAY
ACT_GE_PROPERTY

ACT_HI_ACTINST
ACT_HI_ATTACHMENT
ACT_HI_COMMENT
ACT_HI_DETAIL
ACT_HI_IDENTITYLINK
ACT_HI_PROCINST
ACT_HI_TASKINST
ACT_HI_VARINST

ACT_ID_GROUP
ACT_ID_INFO
ACT_ID_MEMBERSHIP
ACT_ID_USER

act_idm_persistent_token

ACT_PROCDEF_INFO

ACT_RE_DEPLOYMENT
ACT_RE_MODEL
ACT_RE_PROCDEF

ACT_RU_DEADLETTER_JOB
ACT_RU_EVENT_SUBSCR
ACT_RU_EXECUTION
ACT_RU_IDENTITYLINK
ACT_RU_JOB
ACT_RU_SUSPENDED_JOB
ACT_RU_TASK
ACT_RU_TIMER_JOB
ACT_RU_VARIABLE

act_wo_comments
act_wo_related_content

hibernate_sequences


--------------------------------------------------
[開発] Activiti の WEBアプリの接続先DBをデフォルトのH2からPostgreSQLに変える

tag. Activiti BPM REST STS DB PostgreSQL H2 Maven pom

■ /activiti-app/src/main/resources/META-INF/activiti-app/activiti-app.properties
#datasource.driver=org.h2.Driver
#datasource.url=jdbc:h2:mem:activiti;DB_CLOSE_DELAY=-1
#datasource.username=sa
#datasource.password=
#hibernate.dialect=org.hibernate.dialect.H2Dialect

datasource.driver=org.postgresql.Driver
datasource.url=jdbc:postgresql://127.0.0.1:5432/activiti
datasource.username=admin
datasource.password=P@ssword
hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect

■ /activiti-app/pom.xml
　　　　<'!-- 
　　　　<'dependency>
　　　　　　<'groupId>com.h2database<'/groupId>
　　　　　　<'artifactId>h2<'/artifactId>
　　　　<'/dependency>
　　　　<'dependency>
　　　　　　<'groupId>mysql<'/groupId>
　　　　　　<'artifactId>mysql-connector-java<'/artifactId>
　　　　<'/dependency>
　　　　 -->
　　　　<'dependency>
　　　　　　<'groupId>org.postgresql<'/groupId>
　　　　　　<'artifactId>postgresql<'/artifactId>
　　　　　　<'version>42.1.4<'/version>
　　　　　　<'scope>runtime<'/scope>
　　　　<'/dependency>

■ /activiti-app
STS (Eclipse) > Package Explorer > activiti-app > Context Menu > Maven > Update Project



--------------------------------------------------
[開発] PostgreSQLからコマンドでDBのデータをexportする

tag.
DB PostgrSQL export table PSQL pgAdmin

# pgAdmin4 には一括実行的な便利機能なし
# テーブルを1つ選んでコンテキストメニューでexportウィザードを実行せないけん

[1] コマンドプロンプトを実行
[2] PSQLでログインコマンド実行
C:\Users\TestUser> "C:\Program Files\PostgreSQL\9.6\bin\psql.exe" -U admin -d mydatabase
[3] ログインユーザのパスワードを入力
P@ssword
[4] テーブルのexportコマンドを実行 (「C:」は割愛可)
COPY 	SAMPLE_TABLE	 TO '	/tmp/postgres_sonapshot/		SAMPLE_TABLE	.csv' WITH CSV DELIMITER ',' FORCE QUOTE * NULL AS '' HEADER;

cf. テーブル一覧取得
select relname as TABLE_NAME from pg_stat_user_tables;


ref.
第3章　psqlによるPostgreSQLの操作, Windows+Apache＋PHP＋PostgreSQLによるWebアプリケーション－入門編－
http://www.yc.tcu.ac.jp/~yamada/doc/pgsql/0301.html
PostgreSQLのCSV出力(Export)方法
https://qiita.com/cyborg__ninja/items/99efcb5b62a4cef2f156
PostgreSQLにてテーブルやカラムの各種情報を取得するSQL (テーブル一覧, カラム一覧, プライマリーキー情報取得, テーブルのコメントを取得, カラムのコメントを取得)
http://devlights.hatenablog.com/entry/20080226/p1
