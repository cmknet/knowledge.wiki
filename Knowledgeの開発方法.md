CMKナレッジは、knowledgeをforkして開発しています。

Knowledgeの開発環境構築方法や修正方法等についてまとめています。

## 前提条件

* 実際に修正を行う場合は、GitHubアカウントを作成して下さい。
    * [参考：【2019年1月現在】GitHubアカウント作成方法](https://qiita.com/okumurakengo/items/848f7177765cf25fcde0)
    * 二段階認証は、基本的に有効化してください。

## 開発環境
* [Pleiades All in One 4.7](https://mergedoc.osdn.jp/) 
* JDK 8
* Tomcat 8
* [Git for Windows](https://gitforwindows.org/)
* [TortoiseGit](https://tortoisegit.org/)


### 開発環境の注意点
* Gitクライアントについては、利用できるものであればなんでも良いです
* JDK 11は動作しません。必ず、JDK 8を利用してください。
* Eclipseは、基本的に最新でも動作しますが、バージョン差異により一部手順で上手くいかない事があります。

## 開発環境の構築方法

### 1. Pleiades All in Oneのダウンロード・展開
開発環境の構築は、`Pleiades All in One`をダウンロードして展開するだけです。

1. [Pleiades All in One 4.7](https://mergedoc.osdn.jp/)をダウンロードして展開します。
    * JDK 8, Tomcatも展開されます。

### 2. knowledgeリポジトリのclone
cmknet/knowledgeをclone後、`cmk/v1-dev`ブランチに切り替えます。

1. 任意のフォルダ(例：D:¥Repository)にknowledgeをcloneします。
    ```bat
    cd /D D:¥Repository
    git clone https://github.com/cmknet/knowledge.git
    ```
2. knowledgeを`cmk/v1-dev`ブランチに切り替えます。
    ```
    cd knowledge
    git checkout cmk/v1-dev
    ```

### 3. Mavenプロジェクトのインポート
knowledgeをMavenプロジェクトとしてインポートします。

1. Eclipseを起動し、プロジェクトを`Mavenプロジェクト`としてインポートします。
    1. Eclipseのメニューから、`ファイル` ->  `インポート`を選択します。
    2. `Maven` -> `既存Mavenプロジェクト`を選択して次へを選択します。
    3. `ルート・ディレクトリ`で、knowledgeのディレクトリを参照して、完了を選択します。
    4. プロジェクト・エクスプローラにknowledgeが表示されることを確認します。

### 4. Mavenプロジェクトのビルド
knowledgeをビルドできるか確認します。

1. プロジェクトを選択し、メニューの`プロジェクト` -> `クリーン`でビルドする。
    1. ビルドが正常終了することを確認する。
    2. node_modulesなどのダウンロード等、ビルドに時間が掛かります。(特に初回)
    3. ビルド完了後、knowledgeプロジェクトを選択して、リフレッシュ(F5)する。

### 5. knowledgeがビルドエラーになる場合

ビルドエラーになる場合、いくつか理由が考えられます。
以下を確認してください。

* ネットワーク内にプロキシサーバがある場合、プロキシの設定をしないとエラーになります。
  以下の記事を参考にして下さい。
    * [参考：Mavenが会社のプロキシに阻まれて動かないとき](https://qiita.com/shibafu/items/6a9e35ce7a681b8e676f)

* src/main/webapp/bowerフォルダの検証で失敗する場合
    * bowerフォルダは、ビルドによって生成されます。ビルド時に検証エラーになる場合は、検証の対象外にしてください。
    * Eclipseのメニューから、`ウィンドウ` -> `設定`を選択して設定画面を起動します。
    * 左側のメニューから、`検証`を選択後、以下のバリデータを検証対象外にします。
        * HTML構文バリデータ
        * JavaScript検証
        * XMLバリデータ

## knowledgeのローカル起動方法

1. 画面右上の表示から、`JavaEE`パースペクティブを選択して切り替える。
2. Eclipseの`サーバ`ビューから、Tomcat8サーバを新規作成、knowledgeを追加
    1. サーバビューで右クリック -> `新規`を選択する。
    2. Tomcat v8.0サーバを選択して`次へ`を選択する。  
    ![tomcat_new1](./img/tomcat_new1.png)  

    3. knowledgeを追加して、完了を選択する。  
    ![tomcat_new2](./img/tomcat_new2.png)

2. Tomcat8サーバを選択して、開始する。
3. ブラウザで、[http://localhost:8080/knowledge](http://localhost:8080/knowledge) にアクセスする。
    * ページレイアウトが崩れている場合、bowerが配置されていない可能性があります。
    * 上手くいかない場合は、プロジェクトをリフレッシュ後、Tomcatを再起動して下さい。

## knowledgeの初期ユーザ

knowledgeにログインするための初期ユーザは以下を参考にして下さい。

https://information-knowledge.support-project.org/initial-setup-ja

## knowledgeの修正方法

knowledgeは、GitHubを利用して開発します。

* knowledgeを修正する場合はissueを起票して修正してください。
    * 修正する場合は、コミットメッセージでissueに紐づけて下さい。

## knowledge.warファイルの作成方法
`cmk/v1-dev`ブランチにソースをコミットすると、CircleCIでwarファイルが作成されます。

[CircleCI](https://circleci.com/gh/cmknet/workflows/knowledge)にアクセスして、各ジョブのArtifactsからダウンロードしてください。

## knowledgeのリリース方法
knowledgeをリリースする場合、GitHubのリリース機能を利用します。

1. [Releases](https://github.com/cmknet/knowledge/releases)にアクセスします。
2. `Draft a new release`ボタンを押下します。
3. `Tag version`と`Release title`に、タグ名を入力します。
    * 例：`Tag version`、`Relase title`に `v1.13.1-cmk-dev5`を入力
4. `Describe this release` には、修正内容を入力します。
5. `Publish release`ボタンを押下して、リリースします。

リリースすると、CircleCIのジョブが起動して、ビルドが完了するとknowledge.warがリリースページにアップされます。
ダウンロードして利用してください。

## GitHubとCircleCIの連携

ビルドは[CircleCI](https://circleci.com/)によって自動で行われます。
[CircleCI](https://circleci.com/)とGitHubを連携する場合は、以下を参考に認証してください。

* [参考：GitHubとCircleCIを連携させる](https://qiita.com/kooohei/items/4806fdb6b92982e47f81)

## 本番環境へのknowledgeのデプロイ方法

knowledgeは、インフラの方にデプロイしてもらいます。
メールでデプロイ依頼をお願いしています。
