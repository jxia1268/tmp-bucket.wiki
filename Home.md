[開発] The Activiti API - ActivitUserGuide Chap.4 を訳しただけ

----------------------------------------
4.1. The Process Engine API and services

Acitivitiを使用する場合、Engine APIを使用するのが最も一般的
その核となる始点が ProcessEngine
ProcessEngine の構築方法は複数あり > https://www.activiti.org/userguide/index.html#configuration

ProcessEngine を経由して様々がサービスを取得できる － workflow, BPM など
ProcessEngine と 紐づくサービスはいずれもスレッドセーフ

img: https://www.activiti.org/userguide/images/api.services.png
activiti.cfg.xml --> ProcessEngineConfiguration --> ProcessEngine
ProcessEngine --> RepositoryService, RuntimeService, TaskService, ManagementService, IdentityService, HistoryService, FormService

中略

サービスはすべてステートレスなので、クラスタ環境でも容易にActiviti実行可能
サービス間の依存性もなし

■ RepositoryService
Activitiエンジンを使用する上で最初に必要なるサービス
デプロイとプロセス定義を管理および操作するための操作を提供するもの
言うまでもなく、プロセス定義はBPMN 2.0対応のもの
デプロイ単位はActivitiエンジンを内包するパッケージ単位
1つのデプロイで複数のBPMN 2.0 XMLファイルと他のリソースを保持可能。開発者次第。

# デプロイとは、それらデプロイパッケージ(deployment)をエンジンにアップロードするということ
# デプロイで全ての情報はパースされデータベースに永続化される
# デプロイされて初めてシステムに公開したこととなり、プロセスの開始が可能となる

RepositoryService の仕事
- デプロイパッケージ(deployment)やプロセス定義の照会
- デプロイパッケージの一時停止・再開 (デプロイパッケージ全体に対してか各プロセス定義に対して)
　　一時停止により再開するまで当該プロセスに対するいかなる操作も不能になる
- エンジンによって自動生成さえる、デプロイパッケージ(deployment)やプロセス図の関連リソースのリトリーブ
- XMLでなくJavaでのプロセス定義POJOのリトリーブ

■ RuntimeService
RepositoryService が基本的に更新のない静的情報を扱うのに対し、RuntimeService は逆に動的なものを扱う。
RuntimeService は、プロセス定義から新規にプロセスインスタンスを生成/開始させる。
# プロセス定義は、プロセスの各ステップの構造や挙動を定義したもの
# プロセスインスタンスは、プロセス定義の各実行(execution)
# プロセス定義の各プロセスインスタンスは同時に実行可能なもの

RuntimeService は、プロセス変数(process variables)のリトリーブや保管も担う
# プロセス変数(process variables)は、プロセスインスタンスに割り振れるもので、
# そのプロセスの様々なコンストラクタから参照・利用できる
# e.g. an exclusive gateway often uses process variables to determine which path is chosen to continue the process

プロセスインスタンスや実行(execution)の参照もRuntimeServiceで可能となる
# Executions are a representation of the 'token' concept of BPMN 2.0. Basically an execution is a pointer pointing to where the process instance currently is.

RuntimeService は、プロセスインスタンスが処理続行に必要な外部のトリガーを待機している際も使用される
# プロセスインスタンスは様々な待機状態(wait states)を持てる。－ this service contains various operations to signal the instance that the external trigger is received and the process instance can be continued.

■ TaskService
タスクは、実際のユーザのアクションを必要とするもので、ActivitiなどのBPMエンジンにおける核である
以下のようなタスク周辺のものは全てTaskServiceに分類される。

― ユーザ/グループに割り振られたタスクの照会
― プロセスインスタンスに依存しないスタンドアローンなタスクの生成
― 当該タスクがどのユーザに割り振られてるのか、どのユーザが関与するのかを管理
― タスクのクレイム(タスクの横取り, claim)や完了
# Claiming means that someone decided to be the assignee for the task, meaning that this user will complete the task. 
# Completing means doing the work of the tasks. Typically this is filling in a form of sorts.

■ IdentityService
ユーザやグループを作成、更新、削除、照会するサービス
Activiti　は、runtimeで一切ユーザ検証をしていない。
＝タスクは誰にも割り当てられるし、その割り当てられた担当者がシステムに入れるアカウントであるかの検証などしないということ
＝Active Directoryなど他のサービスとLDAPで繋いてActivitiを使用することも可能

■ FormService
FormService は、任意のサービスで、Activiti は、FormService が無くても問題なく作動する。
開始フォーム(start form)とタスクフォーム(task form)がある
開始フォーム － プロセスインスタンスが開始される前にユーザに表示されるフォーム
タスクフォーム － タスクを完了させる際にユーザに表示されるフォーム (憶測込み、原文： a task form is the form that is displayed when a user wants to complete a form.)
フォームを使用する場合はBPMN2.0プロセス定義内にフォームを定義する。

■ HistoryService
Activitiエンジンが取集した履歴データを照会するサービス
プロセスインスタンスの開始時刻や、各タスクの実行者や所要時間

■ ManagementService
Activitiを使用して独自のアプリを実装する分には必要の無いサービス
ManagementService は、以下を担う
－ DBのテーブルや、テーブルのメタデータのリトリーブ
－ Jobの照会や管理操作
# Jobs are used in Activiti for various things such as timers, asynchronous continuations, delayed suspension/activation, etc.

■ DynamicBpmnService
再デプロイ無しにプロセス定義を部分的に変更できるサービス
任意のタスクの担当者を変えたり、サービスタスクのクラス名を変えたり等


----------------------------------------
4.2. Exception strategy

非検査例外 org.activiti.engine.ActivitiException が基底例外
プロセス実行やAPI実行で発生する ActivitiException を除くと以下のようなサブクラスを持つ
ActivitiWrongDbException
ActivitiOptimisticLockingException
ActivitiClassLoadingException
ActivitiObjectNotFoundException
ActivitiIllegalArgumentException
ActivitiTaskAlreadyClaimedException


----------------------------------------
4.3. Working with the Activiti services

すぐに動確したいのなら
Activiti unit test template の org.activiti.MyUnitTest に testUserguideCode を追加して動かせば良い

4.3.1. Deploying the process

src/test/resources/org/activiti/test に VacationRequest.bpmn20.xml を作成し
RepositoryService 使って静的情報をデプロイする
# bpmn20.xml のコードは、https://www.activiti.org/userguide/index.html 参照

｜ProcessEngine processEngine = ProcessEngines.getDefaultProcessEngine;
｜RepositoryService repositoryService = processEngine.getRepositoryService;
｜repositoryService.createDeployment
｜  .addClasspathResource("org/activiti/test/VacationRequest.bpmn20.xml")
｜  .deploy;
｜
｜Log.info("Number of process definitions: " + ｜repositoryService.createProcessDefinitionQuery.count);

4.3.2. Starting a process instance

プロセス定義をActivitiエンジンにデプロイしたら、新規にプロセスインスタンスを開始できる
プロセス定義はいわゆるブループリント

実行状態にあるものは全て RuntimeService で参照可能
プロセスインスタンスは、プロセス定義にあるkeyを指定して開始できる

We’re also providing some process variables at process instance start, because the description of the first user task will use these in its expressions. Process variables are commonly used because they give meaning to the process instances for a certain process definition. Typically, the process variables are what make process instances differ from one another.

｜Map<String, Object> variables = new HashMap<String, Object>;
｜variables.put("employeeName", "Kermit");
｜variables.put("numberOfDays", new Integer(4));
｜variables.put("vacationMotivation", "I'm really tired!");
｜
｜RuntimeService runtimeService = processEngine.getRuntimeService;
｜ProcessInstance processInstance = ｜runtimeService.startProcessInstanceByKey("vacationRequest", variables);
｜
｜// Verify that we started a new process instance
｜Log.info("Number of process instances: " + ｜runtimeService.createProcessInstanceQuery.count);

4.3.3. Completing tasks

プロセスインスタンスが開始されたら、最初のユーザタスクに進む

タスク情報を取得して
｜// Fetch all tasks for the management group
｜TaskService taskService = processEngine.getTaskService;
｜List<Task> tasks = ｜taskService.createTaskQuery.taskCandidateGroup("management").list;
｜for (Task task : tasks) {
｜  Log.info("Task available: " + task.getName);
｜}

タスクを完了させる
｜ask task = tasks.get(0);
｜
｜Map<String, Object> taskVariables = new HashMap<String, Object>;
｜taskVariables.put("vacationApproved", "false");
｜taskVariables.put("managerMotivation", "We have a tight deadline!");
｜taskService.complete(task.getId, taskVariables);

4.3.4. Suspending and activating a process

RepositoryService でプロセス定義をサスペンドできる。
サスペンドされている間は新しいプロセスインスタンスの生成はできない

｜repositoryService.suspendProcessDefinitionByKey("vacationRequest");
｜try {
｜  runtimeService.startProcessInstanceByKey("vacationRequest");
｜} catch (ActivitiException e) {
｜  e.printStackTrace;
｜}

4.3.5. Further reading

Javadoc をご参照あれ

----------------------------------------
4.4. Query API

エンジンからデータを取得して照会する方法は2つ
Query API を使用するか、native queries を使用する

Query API は、型セーフ。任意の条件を渡して使用する
自由自在にSQLを組みたければnative queriesを使用するまで

----------------------------------------
4.5. Variables

プロセスインスタンスが各ステップを実行するのに使用するもので、
Activiti においては variables　と呼ばれ、データベースに保存される
# Variables can be used in expressions (for example to select the correct outgoing sequence flow in an exclusive gateway), in java service tasks when calling external services (for example to provide the input or store the result of the service call), etc.

プロセスインスタンスのみならず、
実行(executions)、ユーザタスクも variables を持てる
各 variable は、ACT_RU_VARIABLE テーブルに一行で格納される
# executions are specific pointers to where the process is active.

｜ProcessInstance startProcessInstanceByKey(String processDefinitionKey, Map<String, Object> variables);

プロセス実行中で variables を追加できる
｜void setVariable(String executionId, String variableName, Object value);
｜void setVariables(String executionId, Map<String, ? extends Object> variables);

ローカルに設定することも可能。
これらは、その実行(execution)でしか参照できない。プロセスインスタンスまで伝搬させたくない情報に有用
# プロセスインスタンスは、実行(executions)をツリー構造で保持する
｜void setVariableLocal(String executionId, String variableName, Object value);
｜void setVariablesLocal(String executionId, Map<String, ? extends Object> variables);

valiables はfetchも可能
# TaskServiceに類似メソッドあることに留意あれ
つまり、実行(executions)などのタスクが、そのタスクでのみ有効なローカルvariablesを持てるということ
現在の実行(execution)ないしタスクのオブジェクトに対してvariablesを設定/リトリーブする

｜execution.getVariables;
｜execution.getVariables(Collection<String> variableNames);
｜execution.getVariable(String variableName);
｜
｜execution.setVariables(Map<String, object> variables);
｜execution.setVariable(String variableName, Object value);

Activiti v5.17以降であれば、varibalesの設定/照会のDBアクセスをより制御するすることも可能
｜Map<String, Object> getVariables(Collection<String> variableNames, boolean ｜fetchAllVariables);
｜Object getVariable(String variableName, boolean fetchAllVariables);
｜void setVariable(String variableName, Object value, boolean fetchAllVariables);

----------------------------------------
4.6. Transient variables

variable の一種でで、さも定番variableのようなもの
ただし、永続化されている訳ではない
特殊ユースケースで有用になる >> ご本家参照

----------------------------------------
4.7. Expressions

Activiti の形式変換は UELを使用している。
# UEL = Unified Expression Language, EE6に組み込まれた仕様

----------------------------------------
4.8. Unit testing

----------------------------------------
4.9. Debugging unit tests

----------------------------------------
4.10. The process engine in a web application

ProcessEngineはスレッドセーフ
マルチスレッドのWebアプリでの使用も可能

----------------------------------------

■ RepositoryService
　－createDeployment
　－deleteDeployment
　－setDeploymentCategory
　－setDeploymentKey
　－getDeploymentResourceNames
　－getResourceAsStream
　－changeDeploymentTenantId
　－createProcessDefinitionQuery
　－createNativeProcessDefinitionQuery
　－createDeploymentQuery
　－createNativeDeploymentQuery
　－suspendProcessDefinitionById
　－suspendProcessDefinitionByKey
　－activateProcessDefinitionById
　－activateProcessDefinitionByKey
　－setProcessDefinitionCategory
　－getProcessModel
　－getProcessDiagram
　－getProcessDefinition
　－isActiviti5ProcessDefinition
　－isProcessDefinitionSuspended
　－getBpmnModel
　－getProcessDiagramLayout
　－newModel
　－saveModel
　－deleteModel
　－addModelEditorSource
　－addModelEditorSourceExtra
　－createModelQuery
　－createNativeModelQuery
　－getModel
　－getModelEditorSource
　－getModelEditorSourceExtra
　－addCandidateStarterUser
　－addCandidateStarterGroup
　－deleteCandidateStarterUser
　－deleteCandidateStarterGroup
　－getIdentityLinksForProcessDefinition
　－validateProcess

■ RuntimeService
ProcessInstance
　－createProcessInstanceBuilder
　－startProcessInstanceByKey
　－startProcessInstanceByKeyAndTenantId
　－startProcessInstanceById
　－startProcessInstanceByMessage
　－startProcessInstanceByMessageAndTenantId
　－deleteProcessInstance
XXX
　－getActiveActivityIds
　－trigger
　－updateBusinessKey
User/Group
　－addUserIdentityLink
　－addGroupIdentityLink
　－addParticipantUser
　－addParticipantGroup
　－deleteParticipantUser
　－deleteParticipantGroup
　－deleteUserIdentityLink
　－deleteGroupIdentityLink
　－getIdentityLinksForProcessInstance
Variables
　－getVariables
　－getVariableInstances
　－getVariableInstancesByExecutionIds
　－getVariablesLocal
　－getVariableInstancesLocal
　－getVariable
　－getVariableInstance
　－hasVariable
　－getVariableLocal
　－getVariableInstanceLocal
　－hasVariableLocal
　－setVariable
　－setVariableLocal
　－setVariables
　－setVariablesLocal
　－removeVariable
　－removeVariableLocal
　－removeVariables
　－removeVariablesLocal
その他
　－getDataObjects
　－getDataObjectsLocal
　－getDataObject
　－getDataObjectLocal
　－createExecutionQuery
　－createNativeExecutionQuery
　－createProcessInstanceQuery
　－createNativeProcessInstanceQuery
　－suspendProcessInstanceById
　－activateProcessInstanceById
Event
　－signalEventReceived
　－signalEventReceivedWithTenantId
　－signalEventReceivedAsync
　－signalEventReceivedAsyncWithTenantId
　－messageEventReceived
　－messageEventReceivedAsync
　－addEventListener
　－removeEventListener
　－dispatchEvent
　－setProcessInstanceName
　－getEnabledActivitiesFromAdhocSubProcess
　－executeActivityInAdhocSubProcess
　－completeAdhocSubProcess
　－getProcessInstanceEvents

■ TaskService
基本操作
　－newTask
　－saveTask
　－deleteTask(s)
　－claim
　－unclaim
　－complete
　－delegateTask
　－resolveTask
　－setPriority
　－setDueDate
User/Group
　－setAssignee
　－setOwner
　－getIdentityLinksForTask
　－addCandidateUser
　－addCandidateGroup
　－addUserIdentityLink
　－addGroupIdentityLink
　－deleteCandidateUser
　－deleteCandidateGroup
　－deleteUserIdentityLink
　－deleteGroupIdentityLink
Query
　－createTaskQuery
　－createNativeTaskQuery
Variable
　－set/get/has/removeVariable(s)
　－set/get/has/removeVariable(s)Local
　－getVariableInstance(s)
　－getVariableInstanceLocal
　－getVariableInstancesLocalByTaskIds
　－getVariableInstancesLocal
その他
　－getDataObject(s)
　－addComment
　－getComment
　－deleteComment(s)
　－getTaskComments
　－getCommentsByType
　－getTaskEvents
　－getEvent
　－getProcessInstanceComments
　－createAttachment
　－saveAttachment
　－getAttachment
　－getAttachmentContent
　－getTaskAttachments
　－getProcessInstanceAttachments
　－deleteAttachment
　－getSubTasks

■ IdentityService
User
　－newUser(String)
　－saveUser(User)
　－createUserQuery()
　－createNativeUserQuery()
　－deleteUser(String)
　－checkPassword(String, String)
　－setAuthenticatedUserId(String)
　－setUserPicture(String, Picture)
　－getUserPicture(String)
　－setUserInfo(String, String, String)
　－getUserInfo(String, String)
　－getUserInfoKeys(String)
　－deleteUserInfo(String, String)
Group
　－newGroup(String)
　－createGroupQuery()
　－createNativeGroupQuery()
　－saveGroup(Group)
　－deleteGroup(String)
Membership
　－createMembership(String, String)
　－deleteMembership(String, String)

■ FormService
基本操作
　－saveFormData(String, Map<String, String>)
StartForm
　－submitStartFormData
　－getStartFormKey
　－getStartFormData
　－getRenderedStartForm
TaskForm
　－submitTaskFormData
　－getTaskFormKey
　－getTaskFormData
　－getRenderedTaskForm

■ HistoryService
ProcessInstance
　－createHistoricProcessInstanceQuery
　－createNativeHistoricProcessInstanceQuery
　－deleteHistoricProcessInstance(String)
　－getHistoricIdentityLinksForProcessInstance(String)
　－createProcessInstanceHistoryLogQuery(String)
ActivityInstance
　－createHistoricActivityInstanceQuery
　－createNativeHistoricActivityInstanceQuery
TaskInstance
　－createHistoricTaskInstanceQuery
　－createNativeHistoricTaskInstanceQuery
　－deleteHistoricTaskInstance(String)
　－getHistoricIdentityLinksForTask(String)
Detail
　－createHistoricDetailQuery
　－createNativeHistoricDetailQuery
VariableInstance
　－createHistoricVariableInstanceQuery
　－createNativeHistoricVariableInstanceQuery

■ ManagementService
getTableCount/Name/MetaData
createTablePageQuery
createJobQuery
createTimerJobQuery
createSuspendedJobQuery
createDeadLetterJobQuery
executeJob
moveXxxJob
deleteJob
deleteTimerJob
setJobRetries
etc.

■ DynamicBpmnService
get/saveProcessDefinitionInfo
changeServiceTaskClassName
changeServiceTaskExpression
changeUserTaskName
changeUserTaskDueDate
changeUserTaskPriority
etc.






