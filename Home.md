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


