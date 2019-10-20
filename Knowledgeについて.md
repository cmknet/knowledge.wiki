Knowledgeの修正方法や、デプロイ方法についてまとめています。

## 開発環境
* [Pleiades All in One 4.7](https://mergedoc.osdn.jp/) 
* JDK 8
* Tomcat 8
* [Git for Windows](https://gitforwindows.org/)
* [TortoiseGit](https://tortoisegit.org/)

※Gitクライアントについては、利用できるものであればなんでも良いです
※JDK 11はおそらく動作しません。必ず、JDK 8を利用してください。

## 開発環境の構築方法

開発環境の構築は、`Pleiades All in One`をダウンロードして展開するだけです。

1. [Pleiades All in One 4.7](https://mergedoc.osdn.jp/)をダウンロードして展開します。
    * JDK 8, Tomcatも展開されます。

## knowledgeのインポート方法

Forkしたknowledgeは、`cmk/v1-dev`ブランチで開発します。

1. 任意のフォルダにknowledgeをcloneします。
    `git clone https://github.com/cmknet/knowledge.git`
2. knowledgeを`cmk/v1-dev`ブランチに切り替えます。
    `git checkout cmk/v1-dev`
2. Eclipseを起動し、プロジェクトを`Mavenプロジェクト`としてインポートします。

## knowledgeのローカル起動方法

Eclipse

## knowledgeの修正方法

knowledgeは、GitHubを利用して開発します。

* knowledgeを修正する場合はissueを起票して修正してください。
    * 修正する場合は、
