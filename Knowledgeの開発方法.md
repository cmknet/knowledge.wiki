CMKナレッジは、knowledgeをforkして開発しています。

Knowledgeの開発環境構築方法や修正方法等についてまとめています。

## 開発環境
* [Pleiades All in One 4.7](https://mergedoc.osdn.jp/) 
* JDK 8
* Tomcat 8
* [Git for Windows](https://gitforwindows.org/)
* [TortoiseGit](https://tortoisegit.org/)

※Gitクライアントについては、利用できるものであればなんでも良いです  
※JDK 11は動作しません。必ず、JDK 8を利用してください。  
※Eclipseは、基本的に最新でも動作します。

## 開発環境の構築方法

開発環境の構築は、`Pleiades All in One`をダウンロードして展開するだけです。

1. [Pleiades All in One 4.7](https://mergedoc.osdn.jp/)をダウンロードして展開します。
    * JDK 8, Tomcatも展開されます。

※最新の`Pleiades All in One`をダウンロードしても問題ありません。

## knowledgeのインポート方法

Forkしたknowledgeは、`cmk/v1-dev`ブランチで開発します。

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
3. Eclipseを起動し、プロジェクトを`Mavenプロジェクト`としてインポートします。
    1. Eclipse1のメニューから、`ファイル` ->  `インポート`を選択する。
    2. `Maven` -> `既存Mavenプロジェクト`を選択して次へを選択する。
    3. `ルート・ディレクトリ`で、knowledgeのディレクトリを参照して、完了を選択する。
    4. プロジェクト・エクスプローラにknowledgeが表示されることを確認する。

## knowledgeのローカル起動方法

1. 画面右上の表示から、`JavaEE`パースペクティブを選択して切り替える。
2. Eclipseの`サーバ`ビューから、Tomcat8サーバを新規作成、knowledgeを追加
    ```
    サーバビューで右クリック -> 「新規」を選択 -> Tomcat v8.0サーバを選択して「次へ」。
    knowledgeを追加して、完了する。
    ```
2. Tomcat8サーバを選択して、開始する。
3. http://localhost:8080/knowledge にアクセスする。

## knowledgeの修正方法

knowledgeは、GitHubを利用して開発します。

* knowledgeを修正する場合はissueを起票して修正してください。
    * 修正する場合は、コミットメッセージでissueに紐づけて下さい。

## knowledge.warファイルの作成方法
`cmk/v1-dev`ブランチにソースをコミットすると、CircleCIでwarファイルが作成されます。

[CircleCI](https://circleci.com/gh/cmknet/workflows/knowledge)にアクセスして、各ジョブのArtifactsからダウンロードしてください。

## knowledgeのリリース方法
knowledgeをリリースする場合、GitHubのリリース機能を利用します。

[Releases](https://github.com/cmknet/knowledge/releases)にアクセスして、`Draft a new release`ボタンからリリースしてください。

リリースすると、CircleCIのジョブが起動して、ビルドが完了するとknowledge.warがリリースページにアップされます。
ダウンロードして利用してください。

## knowledgeのデプロイ方法

knowledgeは、インフラの方にデプロイしてもらいます。
メールでデプロイ依頼をお願いしています。
