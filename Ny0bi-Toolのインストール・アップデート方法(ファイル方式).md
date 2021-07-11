# v1.0より、Chrome Web Storeで配信されるようになったため、[Web Store版](https://chrome.google.com/webstore/detail/ny0bi-tool/lkmfjlmabmkedlocaclfgbemmdofjfjg)をご利用ください
**なおWeb Storeではアップデートは自動的に行われるため、アップデートのことは特に気にすることなく利用が出来ます！**

以下の方法は推奨されなくなりました。

<br>
<br>
<br>

# 拡張機能をインストール/アップデートする方法(ファイル方式)

ここでは、Ny0bi Toolをファイルからインストールしたり、アップデートをする方法を説明します。

# ファイルをダウンロードする
## リリース版

### 手動

[リリースのページ](https://github.com/CoreNion/Ny0bi_Tool/releases/)にて、常用に適したバージョンを配布しています。

Latest releaseとあるものが最新版です。

利用したいバージョンの、Source code (zip)をダウンロードし、解凍してください。

### 拡張機能のアップデートの確認経由(Version 0.2以降)

v0.2以降からは、拡張機能からアップデートを確認できるようになりました。

詳しくは、[メニューの使い方](https://github.com/CoreNion/Ny0bi_Tool/wiki/Ny0bi-Tool%E3%81%AE%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC(%E3%83%9D%E3%83%83%E3%83%97%E3%82%A2%E3%83%83%E3%83%97%E3%83%9A%E3%83%BC%E3%82%B8)%E3%81%AE%E5%87%BA%E3%81%97%E6%96%B9%E3%82%84%E4%BD%BF%E3%81%84%E6%96%B9)をご覧ください。

## Canary版

このバージョンは、開発ブランチにてプッシュが行われた時に、GitHub Actionsで自動的にその時点のNy0bi Toolをzipに圧縮し配信されるバージョンです。

**簡単に言うと、Canary版は開発途中のバージョンなので、常用には適していません。 自己責任で利用してください。**

なお、リリース版のリリース前後の期間は発行されない場合があります。

現在このバージョンではアップデート機能は利用できません。

[リリースのページ](https://github.com/CoreNion/Ny0bi_Tool/releases/)でPre-releaseと書いているものがCanary版です。

Ny0bi_Tool_(コミット番号).zipをダウンロードし、解凍してください。

# インストールする

まず、Chrome拡張機能のページを開きます。
<details>
<summary>開き方が分からない場合</summary>
右上の︙(三点のボタン)押してメニューを開き、その他ツールにカーソルを合わせ、拡張機能をクリックします。

</details>

サイトを開いたら、初めてインストールする場合や、デベロッパーモードをオンにしたことが無い場合は、右上のデベロッパーモードモードをオンにします

そして、 **「パッケージ化されていない拡張機能を読み込む」** をクリックします。
![拡張機能のページでの操作方法](https://cnion.ml/media/Ny0bi_Tool_Wiki/ExtensionPageInfo.png)

すると、ディレクトリ(フォルダー)を選択する画面になるので、Ny0bi_Toolがあるフォルダーに行き、「選択」ボタンを押してください。
![フォルダーの選択方法(macOS)](https://cnion.ml/media/Ny0bi_Tool_Wiki/SelectFolderInfo.png)

以上で完了です。

[Ny0bi Toolにはメニューが付いています。ぜひ利用してみてください。](https://github.com/CoreNion/Ny0bi_Tool/wiki/Ny0bi-Tool%E3%81%AE%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC(%E3%83%9D%E3%83%83%E3%83%97%E3%82%A2%E3%83%83%E3%83%97%E3%83%9A%E3%83%BC%E3%82%B8)%E3%81%AE%E5%87%BA%E3%81%97%E6%96%B9%E3%82%84%E4%BD%BF%E3%81%84%E6%96%B9)

# 旧バージョンのNy0bi Toolを削除する(アップデートのみ)

アップデートの場合、旧バージョンのNy0bi Toolは上書きされないため、削除が必要です。

**削除しないと、不具合が発生する可能性があります。**

Chromeの拡張機能のページを開き、旧バージョンのNy0bi Toolの項目にある削除ボタンを押してください。

# 注意事項

インストールの性質上、インストール後Chromeを起動する時に警告が出る場合があります。 ご了承ください。

重要な更新があった場合には、Twitterやslackでお知らせする予定です