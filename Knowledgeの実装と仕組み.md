Knowledgeの実装や仕組みについて解説します。

## リクエスト処理の流れ

![knowledge_control](./img/knowledge_control.png)

knowledgeは、MVCアーキテクチャで実装されています。
基本的に、Controlがリクエストを受け、Logicがエンティティを処理、JSPがビューとして結果を返します。

| 要素    | 概要                                          |
|---------|-----------------------------------------------|
| Control | リクエストを受け、必要なLogicに処理を依頼する |
| Logic   | 業務処理。データの検索・登録等を行う          |
| JSP     | JSP。ページの表示処理を行う                   |

## サーブレットフィルタ

knowledgeは、ほとんどの機能をサーブレットフィルタを起点として動作します。

サーブレットフィルタは、web.xmlで定義しています。

ブラウザから受け付けたURLは、以下のフィルタを通して、処理すべきフィルタが実行されます。

以下のフィルタので重要なのは、ControlFilterです。
ControlFilterが、URLから実行するControlを判断・実行してブラウザに結果を返します。

| フィルタ              | 概要                                                       |
|-----------------------|------------------------------------------------------------|
| EncodingFilter        | リクエストのエンコーディングを設定するフィルタ             |
| SeqFilter             | レスポンスのヘッダを設定するフィルタ                       |
| LoggingFilter         | リクエストのログを出力するフィルタ                         |
| ApiFilter             | WebAPIの場合に、トークンにより認証を行うフィルタ           |
| AuthenticationFilter  | 認証を行うためのフィルタ                                   |
| MultipartFilter       | multipart/form-dataを処理するためのフィルタ                |
| MaintenanceModeFilter | メンテナンスモード時に管理者のみアクセス可能にするフィルタ |
| ControlFilter         | Controlクラスのメソッドを実行するフィルタ                  |

## Control(コントローラ)

ブラウザからのリクストをServletコンテナが受け、ControlFilterがURLから対応するControlのメソッドを実行します。

* Controlは、Logicクラスの処理を実行して、データの検索・登録処理などを行います。
* ビューでデータが参照できるように、リクエストの属性としてデータを設定します。
* 必要な処理を行った後、ビュー(JSP)にフォワードして、結果をHTMLとしてブラウザに返します。

以下のディレクトリにControlのソースが格納されています。

* knowledge/src/main/java/org/support/project/knowledge/control

以下はControlクラスの一覧です。ページURLは、`ControlクラスURL/メソッド名`になります。

| Controlクラス名                    | ControlクラスURL            | 備考                     |
|------------------------------------|-----------------------------|--------------------------|
| IndexControl                       | index                       |                          |
| admin/AggregateControl             | admin.aggregate             |                          |
| admin/ConfigControl                | admin.config                |                          |
| admin/CustomServiceControl         | admin.customservice         |                          |
| admin/DatabaseControl              | admin.database              |                          |
| admin/LdapControl                  | admin.ldap                  |                          |
| admin/LoggingControl               | admin.logging               |                          |
| admin/MailControl                  | admin.mail                  |                          |
| admin/MailhookControl              | admin.mailhook              |                          |
| admin/MailTemplateControl          | admin.mailtemplate          |                          |
| admin/NoticeControl                | admin.notice                |                          |
| admin/PinControl                   | admin.pin                   |                          |
| admin/ProxyControl                 | admin.proxy                 |                          |
| admin/SystemConfigControl          | admin.systemconfig          |                          |
| admin/TemplateControl              | admin.template              |                          |
| admin/UsersControl                 | admin.users                 |                          |
| admin/WebhookControl               | admin.webhook               |                          |
| api/AttachControl                  | api.attach                  | JSON形式                 |
| api/GroupsControl                  | api.groups                  | JSON形式                 |
| api/KnowledgesControl              | api.knowledges              | JSON形式                 |
| api/SampleControl                  | api.sample                  | JSON形式                 |
| api/UsersControl                   | api.users                   | JSON形式                 |
| open/AccountControl                | open.account                |                          |
| open/EmojiControl                  | open.emoji                  |                          |
| open/EventControl                  | open.event                  |                          |
| open/FileControl                   | open.file                   |                          |
| open/IntervalControl               | open.interval               |                          |
| open/KnowledgeControl              | open.knowledge              | ナレッジの一覧ページなど |
| open/LanguageControl               | open.language               |                          |
| open/LicenseControl                | open.license                |                          |
| open/NoticeControl                 | open.notice                 |                          |
| open/PasswordInitializationControl | open.passwordinitialization |                          |
| open/SignupControl                 | open.signup                 |                          |
| open/SurveyControl                 | open.survey                 |                          |
| open/TagControl                    | open.tag                    |                          |
| open/ThemaControl                  | open.thema                  |                          |
| open/api/KnowledgeSearchControl    | open.api.knowledgesearch    | JSON形式                 |
| open/api/UserApiControl            | open.api.userapi            | JSON形式                 |
| protect/AccountControl             | protect.account             |                          |
| protect/ConfigControl              | protect.config              |                          |
| protect/ConnectControl             | protect.connect             |                          |
| protect/DraftControl               | protect.draft               |                          |
| protect/EventControl               | protect.event               |                          |
| protect/FileControl                | protect.file                |                          |
| protect/GroupControl               | protect.group               |                          |
| protect/KnowledgeControl           | protect.knowledge           | ナレッジの編集ページなど |
| protect/NotificationControl        | protect.notification        |                          |
| protect/NotifyControl              | protect.notify              |                          |
| protect/StockControl               | protect.stock               |                          |
| protect/SurveyControl              | protect.survey              |                          |
| protect/TargetControl              | protect.target              |                          |
| protect/TokenControl               | protect.token               |                          |


## Logic(ロジック)

Controlから実行され、データの検索や登録などの処理を担います。

* トランザクション境界はLogicに対して行われており、Logicが実行されるとAOPでトランザクション開始されます。
* データのアクセスはDaoクラスを通して、エンティティの取得・操作を行います。
* 全文検索は、Apache Luceneを使っており、ナレッジの検索を行います。

以下のディレクトリにLogicのソースが格納されています。

* knowledge/src/main/java/org/support/project/knowledge/logic

## JSP(ビュー)

Controlがリクエストの属性に設定したデータを取得し、HTMLを生成します。

* リクエストからデータを取得して、HTMLを生成

以下のディレクトリにJSPのソースが格納されています。

* knowledge/src/main/webapp/WEB-INF/views

また、HTMLではいくつか必要なJavaScriptライブラリを読み込んでいます。
JavaScriptはbowerで管理されており、ビルド時にglupタスクでビルドされます。
