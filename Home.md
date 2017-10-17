[開発] ワークフローエンジンのActivitiという奴

tag. BPMN Activiti API Engine Query

Activitiのcomponent群－3つ
◎ モデリング－Activiti Modeler, Activiti Designer*, Activiti Kickstart
◎ ランタイム － Activiti Engine
◎ 管理 － Activiti　Explorer, Activiti REST

* Eclipse > Install New Software
Name: Activiti BPMN 2.0 designer (任意)
Location: https://activiti.org/designer/update/
# location は、http://activiti.org/designer/update/ もトライする価値あり
# ダメな場合はzipをDLして解凍し、local locationを指定すれば良い筈だが、
# zip のDLが見つからない
ref. http://docs.alfresco.com/5.2/tasks/wf-install-activiti-designer.html

Activiti Engineの利用方法 － 2つ
◎ Activiti Engineをライブラリとして業務アプリに組み込む方法。
◎ 業務アプリからRESTでActiviti Engineアプリのサービスを呼ぶ方法

------------------------------

Activitiが提供するAPIは二つ－エンジンAPIとクエリAPI
まずは、Engine API (Process Engine API)から。

■ Process Engine API
始点となるのがProcessEngine － 複数の方法から作成される
ProcessEngineから様々なServiceを取得できる
サービスは、workflowやBPM メソッドを保有する
ProcessEngineとServiceオブジェクトはスレッドセーフで、いずれのサービスもステートレス

activiti.cfg.xml --> ProcessEnginConfiguration --> ProcesEngine
--> RepositoryService, TaskService, IndetityService, FormService, RuntimeService, ManagementService, HistoryService

e.g.
// すべてのactiviti.cfg.xml と activiti-context.xmlを読み込んでインスタンスを初期化生成する
// activiti.cfg.xml は、ProcessEngineConfiguration
// .createProcessEngineConfigurationFromInputStream(inputStream)
// .buildProcessEngine() で読まれ、activiti-context.xml は、Spring が読み込む
ProcessEngine processEngine = ProcessEngines.getDefaultProcessEngine(); 
RepositoryService repositoryService = processEngine.getRepositoryService();

■ RepositoryService 
static informationな位置づけ。(変更頻度は高くない)

■ RuntimeService 
RepositoryServiceと対照的で、staticでない
プロセス定義に準じて新規Processインスタンスを開始させる。
各プロセスの変数を格納しているのがこのRuntimeService

■ TaskService
BPMのタスク関連の処理を担うもの

■ IdentityServce
グループとユーザを管理するサービス
留意：
Activitiは、そんなにvalidation掛けない。－LDAPやAcitive Directoryとの連携も想定している為

■ FormService
任意のサービス
start form と task form が概念のもの
start formは、userがprocessを開始させる前に呼ばれるもので、
task formは、userが任意のformをcompleteさせたい時に呼ばれる

■ HistoryService
履歴情報を見るためのもの

■ ManagementService
Activitiを使ったアプリのカスタマイズで必要ないもの
DBやTableのメタ情報を管理する

■ DynamicBpmnService
デプロイ無しにプロセス定義を部分的に変更できる

Activii APIでの例外は、非検査例外のorg.activiti.engine.ActivitiExceptionが投げられる


■ なんとなく流れ
プロセスを定義して
プロセスをデプロイして
プロセスインスタンスを開始して
タスクをコンプリートしてく

----------

プロセス定義ファイルの作成
<?xml version="1.0" encoding="UTF-8" ?>
<definitions id="definitions"
　　　　　　 targetNamespace="http://activiti.org/bpmn20"
　　　　　　 xmlns="http://www.omg.org/spec/BPMN/20100524/MODEL"
　　　　　　 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
　　　　　　 xmlns:activiti="http://activiti.org/bpmn">

　<process id="vacationRequest" name="Vacation request">
　　...

そのプロセスをデプロイしてActiviti Engine に認識させる
デプロイによって当該プロセスの情報がDBに登録される
ProcessEngine processEngine = ProcessEngines.getDefaultProcessEngine();
RepositoryService repositoryService = processEngine.getRepositoryService();
repositoryService.createDeployment()
　.addClasspathResource("org/activiti/test/VacationRequest.bpmn20.xml")
　.deploy();
Log.info("Number of process definitions: " + repositoryService.createProcessDefinitionQuery().count())

プロセスインスタンスを開始させる
デプロイできたらプロセスインスタンスを開始できる
各プロセスインスタンスの状態はRuntimeServiceで確認できる
各プロセスインスタンス特有の情報はプロセス変数で保持する。
それらを基にインスタンスは生成させる

Map<String, Object> variables = new HashMap<String, Object>();
variables.put("employeeName", "Kermit");
variables.put("numberOfDays", new Integer(4));
variables.put("vacationMotivation", "I'm really tired!");

RuntimeService runtimeService = processEngine.getRuntimeService();
ProcessInstance processInstance = runtimeService.startProcessInstanceByKey("vacationRequest", variables);

// Verify that we started a new process instance
Log.info("Number of process instances: " + runtimeService.createProcessInstanceQuery().count());

インスタンスを開始したら次はユーザタスクの実行
各ユーザ事にタスクを保持する箱がある
// Fetch all tasks for the management group
TaskService taskService = processEngine.getTaskService();
List<Task> tasks = taskService.createTaskQuery().taskCandidateGroup("management").list();
for (Task task : tasks) {
　Log.info("Task available: " + task.getName());
}

各タスクを順次にcompleteすることでプロセスが進む
Task task = tasks.get(0);
Map<String, Object> taskVariables = new HashMap<String, Object>();
taskVariables.put("vacationApproved", "false");
taskVariables.put("managerMotivation", "We have a tight deadline!");
taskService.complete(task.getId(), taskVariables);

プロセスをサスペンドさせることも可能
サスペンドさせるとreactivateするまで新規プロセスインスタンスの生成はできなくなる
repositoryService.suspendProcessDefinitionByKey("vacationRequest");
try {
　runtimeService.startProcessInstanceByKey("vacationRequest");
} catch (ActivitiException e) {
　e.printStackTrace();
}

===============================================================================

[開発] ワークフローエンジン Activiti のカスタマイズ方法

tag. BPMN Activiti Spring customize activiti-ctx.cfg.xml context-param

■ 備考

事半ばで放置中
Activiti Explorer が v6でも現役なのかが知りたい

以下は、軽量なSpringのブランクプロジェクトで出直しするが宜し。

あと User Guide にあった以下の記述も気になる

6.2.2. Using Spring beans from a process
When expressions or scripts use Spring beans, those beans have to be available to the engine when executing the process definition. If you are building your own webapp and you configure your process engine in your context as described in the spring integration section, that is straightforward. But bear in mind that you also should update the Activiti rest webapp with that context if you use it. You can do that by replacing the activiti.cfg.xml in the activiti-rest/lib/activiti-cfg.jar JAR file with an activiti-context.xml file containing your Spring context configuration.

--------------------

Activitiを拡張するも独自のアプリに組み込むもProcessEngineを設定をいじれば良い。

□ 参考
ダウンロード
https://www.activiti.org/download-links
activiti-6.0.0.zip (warファイルのみ版) >> https://github.com/Activiti/Activiti/releases/download/activiti-6.0.0/activiti-6.0.0.zip
Activiti-6.0-release.zip (リポジトリ全部) >> https://github.com/Activiti/Activiti/archive/6.0-release.zip
cf.
https://github.com/Activiti/Activiti/tree/6.0-release

ご本家のサンプル達
https://github.com/Activiti/Activiti/tree/6.0-release/modules/activiti-spring-boot/spring-boot-samples
ご本家のプロジェクト達
https://github.com/activiti
前versionからの変更箇所
https://www.activiti.org/migration.html

■ Activitiの設定ファイルの読み込み
アプリのweb.xmlにて以下のようにActivitiの設定ファイル(activiti-ctx.cfg.xml)を読み込むようcontext-paramを指定する。
もしくは、既存のBean定義ファイルにimportさせる。
# 単純な軽量の実験アプリを作るのなら前者(context-paramでクラスパスを指定する方法)
# そこそこのボリュームのアプリに組み込むのなら後者(既存のBean定義ファイルにimportさせる方法)が良かろう
# web.xmlとかミドル寄りより既存bean定義ファイルなどまだアプリ寄りなとこのが問題切り分けが楽そうだから

□ context-paramを指定する場合
<'?xml version='1.0' encoding='UTF-8'?>
<'!DOCTYPE web-app PUBLIC "-//Sun Microsystems, Inc.//DTD Web Application 2.3//EN" "http://java.sun.com/dtd/web-app_2_3.dtd">

<'web-app>
	<'!-- Spring Application Context location -->
	<'context-param>
		<'param-name>contextConfigLocation<'/param-name>
		<'!-- Root ApplicationContext -->
		<'param-value>
			classpath*:META-INF/spring/applicationContext.xml
			classpath*:META-INF/spring/spring-security.xml
			classpath*:META-INF/activiti/activiti-ctx.cfg.xml
		<'/param-value>
	<'/context-param>

Activitiの設定ファイルでProcessEngineの設定を定義する
/activitistudy/src/main/resources/META-INF/activiti/activiti-ctx.cfg.xml

□ 既存のBean定義ファイルにimportさせる場合
/activitistudy/src/main/resources/META-INF/spring/applicationContext.xml
<'import resource="classpath:/META-INF/activiti/activiti-ctx.cfg.xml" />


■ Activitiの設定ファイルの定義例
/activitistudy/src/main/resources/META-INF/spring/applicationContext.xml
サンプルはActivitiのテストコードに格納されているクラス参照
# Eclipse で Activiti 一式を import した後、
# id="processEngineConfiguration" で CTRL+SHIFT+L すれば良い

<'beans xmlns="http://www.springframework.org/schema/beans"
　　　 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
　　　 xsi:schemaLocation="http://www.springframework.org/schema/beans　 http://www.springframework.org/schema/beans/spring-beans.xsd
　　　　">

　　<'!-- 用途に合ったProcessEngineConfiguration実装クラスを指定すること -->
　　<'bean id="processEngineConfiguration" class="org.activiti.spring.SpringProcessEngineConfiguration">
　　　　<'!-- デフォルトの規定クラス ProcessEngineConfigurationImpl を使用する場合は
			h2, hsql, mysql, oracle, postgres, mssql, db2 から選択する
			参照: org.activiti.engine.impl.cfg.ProcessEngineConfigurationImpl.databaseTypeMappings
　　　　 -->
　　　　<'property name="databaseType" value="postgres"/>
　　　　<'property name="dataSource" ref="dataSource"/><'!-- activitistudy-env.xmlに定義済みのbeanをDI -->
　　　　<'property name="transactionManager" ref="transactionManager"/><'!-- activitistudy-env.xmlに定義済みのbeanをDI -->

　　　　<'property name="databaseSchemaUpdate" value="true"/>
　　　　<'property name="deploymentResources" value="classpath*:/process/*.bpmn20.xml"/>
　　<'/bean>

　　<'bean id="processEngine" class="org.activiti.spring.ProcessEngineFactoryBean">
　　　　<'property name="processEngineConfiguration" ref="processEngineConfiguration"/>
　　<'/bean>

<'/beans>


■ 依存関係の追記
/activitistudy/pom.xml
　　　　<'dependency>
　　　　　　<'groupId>org.activiti<'/groupId>
　　　　　　<'artifactId>activiti-engine<'/artifactId>
　　　　　　<'version>6.0.0<'/version>
　　　　<'/dependency>
　　　　<'dependency>
　　　　　　<'groupId>org.activiti<'/groupId>
　　　　　　<'artifactId>activiti-spring<'/artifactId>
　　　　　　<'version>6.0.0<'/version>
　　　　<'/dependency>

project > context menu > Maven > Update Project

■ ProcessEngineConfiguration の実装クラス
どれ使うべきかよく分からない時は取り合えずStandaloneProcessEngineConfigurationを使っとけ

org.activiti.engine.ProcessEngineConfiguration
　⎿ ProcessEngineConfigurationImpl - org.activiti.engine.impl.cfg
　　　　├ JtaProcessEngineConfiguration
　　　　├ MultiSchemaMultiTenantProcessEngineConfiguration - org.activiti.impl.cfg.multitenant
　　　　├ SpringProcessEngineConfiguration
　　　　⎿ StandaloneProcessEngineConfiguration
　　　　　　　⎿ StandaloneInMemProcessEngineConfiguration

■ ProcessEngine のビルド方法

方法① デフォルト構成ファイルからProcessEngineを生成する
ProcessEngine processEngine = ProcessEngineConfiguration.createProcessEngineConfigurationFromResourceDefault().buildProcessEngine();
独自設定する場合は、buildProcessEngineを呼ぶ前に
ProcessEngine processEngine = ProcessEngineConfiguration.createProcessEngineConfigurationFromResourceDefault()
　　.setMailServerHost("gmail.com").setJdbcUsername("mickey").setJdbcPassword("mouse")
　　.buildProcessEngine();

方法② 独自の構成ファイルからProcessEngineを生成する
ProcessEngine processEngine = ProcessEngineConfiguration.createStandaloneProcessEngineConfiguration().buildProcessEngine();
# Standaloneで生成される＝トランザクションはActivitiがサービス毎に管理する

方法③ 試験時に有用な方法
ProcessEngine processEngine = ProcessEngineConfiguration.createStandaloneInMemProcessEngineConfiguration().buildProcessEngine();

■ Activiti の資材本体と Activiti 資材同士の依存性 - based on Master branch, as of 20171017
https://github.com/Activiti/Activiti

- activiti-bpmn-converter >> depends on -- activiti-bpmn-model, activiti-process-validation, activiti-bpmn-layout -- parent: activiti-root
- activiti-bpmn-layout >> depends on -- activiti-bpmn-model -- parent: activiti-root 
- activiti-bpmn-model >> depends on -- nothing -- parent: activiti-root
- activiti-engine >> depends on -- activiti-bpmn-converter, activiti-bpmn-model, activiti-process-validation -- parent: activiti-root
- activiti-image-generator >> depends on -- activiti-bpmn-model -- parent: activiti-root
- activiti-json-converter >> depends on -- activiti-bpmn-model, activiti-bpmn-converter -- parent: activiti-root
activiti-process-validation >> depends on -- activiti-bpmn-model -- parent: activiti-root
activiti-spring >> depends on -- activiti-engine -- parent: activiti-root

activiti-root
https://mvnrepository.com/artifact/org.activiti/activiti-root/6.0.0
# 相互参照してる？
activiti-secure-tasks	6.0.0
activiti-engine (BPM Engine)	6.0.0
activiti-spring	6.0.0
activiti-bpmn-model	6.0.0
activiti-bpmn-converter	6.0.0
activiti-json-converter	6.0.0
activiti-explorer	5.22.0
activiti-simple-workflow	5.22.0
activiti-common-rest	6.0.0
activiti-rest	6.0.0
activiti-dmn-api	6.0.0
activiti-dmn-engine	6.0.0
activiti-dmn-model	6.0.0
activiti-dmn-xml-converter	6.0.0
activiti-dmn-json-converter	6.0.0
activiti-dmn-rest	6.0.0
activiti-dmn-engine-configurator	6.0.0
activiti-form-model	6.0.0
activiti-form-api	6.0.0
activiti-form-json-converter	6.0.0
activiti-form-engine	6.0.0
activiti-form-engine-configurator	6.0.0
activiti-camel	6.0.0
activiti-mule	6.0.0
activiti-crystalball	6.0.0
activiti-webapp-rest2 (Web App)	6.0.0
activiti-cxf	6.0.0
activiti-bpmn-layout	6.0.0
activiti-process-validation	6.0.0
activiti-image-generator	6.0.0
activiti5-engine	6.0.0
activiti5-spring	6.0.0
activiti5-compatibility	6.0.0
activiti5-spring-compatibility	6.0.0
activiti-jmx	6.0.0


■ Referenced file contains errors
依存するライブラリのバージョンに矛盾があるとBean定義にエラーが出る。
Description	Resource	Path	Location	Type
Referenced file contains errors (project-aware://activitistudy/org/springframework/beans/factory/xml/spring-beans-4.3.xsd).　For more information, right click on the message in the Problems View and select "Show Details..."	activitistudy-infra.xml	/activitistudy/src/main/resources/META-INF/spring	line 1	XML Problem
Referenced file contains errors (project-aware://activitistudy/org/springframework/beans/factory/xml/spring-tool-4.3.xsd).　For more information, right click on the message in the Problems View and select "Show Details..."	activitistudy-infra.xml	/activitistudy/src/main/resources/META-INF/spring	line 1	XML Problem
Referenced file contains errors (project-aware://activitistudy/org/springframework/context/config/spring-context-4.3.xsd).　For more information, right click on the message in the Problems View and select "Show Details..."	activitistudy-infra.xml	/activitistudy/src/main/resources/META-INF/spring	line 1	XML Problem
自分のアプリpomにて使用するバージョンを上書き定義して、プロジェクト＞Maven＞Update Project＞プロジェクトクリーンすれば良いが、
スパゲッティ過ぎて断念。。。
	<'dependencies>
		<'dependency>
			<'groupId>org.springframework<'/groupId>
			<'artifactId>spring-beans<'/artifactId>
			<'version>${org.springframework.version}<'/version>
		<'/dependency>
	<'/dependencies>
　　<'properties>
　　　　<'!-- == Spring Version == --><'!-- althoug activiti-webapp-rest2 is using 4.2.5.RELEASE. -->
　　　　<'org.springframework.version>4.3.5.RELEASE<'/org.springframework.version>
　　<'/properties>


