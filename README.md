[日本語](README.md) | [English](README.en.md)

**世界の迷子を救いたい。**

# 『あれ』のマップを作るツール

（…略して「あれマップ」 / AreMap）

『あのゲーム』のワールドを上から眺めるマッピングツールです。<br>
Minecraft Java Editionのセーブデータに格納されたワールドデータを開くと、オーバーワールドを色分けした地図として表示します。

MODの導入は不要です。表示している範囲の地図、または地図全体をPNG画像として出力できます。日本語と英語に対応しています。

> **このツールは、Minecraftの非公式ツールです。MojangおよびMicrosoftの承認を受けておらず、両社とは提携していません。**

## 目次

- [ワールドデータの取り扱い](#ワールドデータの取り扱い)
- [画面](#画面)
- [主な機能](#主な機能)
- [地図のPNG出力例](#地図のpng出力例)
- [対応環境](#対応環境)
- [ダウンロード](#ダウンロード)
- [公式サイト・取扱説明書](#公式サイト取扱説明書)
- [利用条件・同梱ソフトウェアのライセンス](#利用条件同梱ソフトウェアのライセンス)
- [バイオーム名の出典](#バイオーム名の出典)
- [開発元](#開発元)

## ワールドデータの取り扱い

ワールドデータは読み取り専用で扱い、Minecraft本体の動作とデータの保全を優先する設計です。Minecraft本体やワールドデータを書き換えることはありません。

地図はリアルタイム表示ではなく、データの最新保存時点のワールドを描画します。Minecraftの自動保存などと重なって読み込みに失敗した場合は、1分ほど待ってから再度読み込んでください。

PNG画像はアプリの既定フォルダに保存するほか、任意の場所を選べます。うっかり上書きなどを防ぐため、ワールドデータのセーブフォルダ内には保存できません。<br>
ワールドを別のMinecraftバージョンへ移行する前には、バックアップしてください。

## 画面

<a href="docs/images/map-preview_01.webp"><img src="docs/images/map-preview_01.webp" alt="あれマップの画面。上部にメニュー、地図上にカボチャのアイコンと赤い旗" width="500"></a>

### 【画面の説明】

- タイトルバー：**アプリ名―開いているワールド名**が表示されます。
- メニューバー：「**ファイル**」「**移動**」「**表示**」「**Language**」「**ヘルプ**」
- 主画面：**地図を表示**します。
- ウインドウ：**ドラッグでサイズを変更**できます。ウインドウサイズにあわせて描画範囲が変わります。

### 【アイテムの説明】

- カボチャのアイコン：取得できた場合の、オーバーワールドでの最終セーブ時点のプレイヤー位置です。
- 旗：ワールドの初期スポーン地点です。初期色は赤で、「表示」から色を変更できます。AreMap264では、変更した色を次回起動時にも復元します。

## 主な機能

| 機能 | できること |
| --- | --- |
| ワールドを開く | 保存先を選び、セーブデータにあるオーバーワールドの地形を表示します。<br>開いた直後は、取得できたプレイヤーの最終保存位置を中央に表示します。取得できない場合や別ディメンションにいる場合は、初期スポーンを中央に表示します。 |
| 地図を移動・拡大・縮小する | 左ドラッグで見たい場所へ移動できます。<br>マウスホイールで地図の拡大率を変えることもできます。 |
| 座標へジャンプする | X・Z座標を入力して、指定した場所へ移動できます。<br>※セーブデータに保存されていない座標へは移動できません。 |
| ワールドを再読み込みする | Minecraftで保存した最新のデータを読み直して、地図に反映できます。<br>アプリを再起動する必要はありません。 |
| 地図をPNGで保存する | 画面に表示している範囲、または地図全体を画像として保存できます。<br>保存形式はPNG画像です。 |

## 地図のPNG出力例

<table>
  <thead><tr><th>画面に表示している範囲</th><th>地図全体</th></tr></thead>
  <tbody>
    <tr>
      <td align="center"><a href="docs/images/map-export-view.webp"><img src="docs/images/map-export-view.webp" alt="画面に表示している範囲を書き出した地図" width="320"></a></td>
      <td align="center"><a href="docs/images/map-export-full.webp"><img src="docs/images/map-export-full.webp" alt="地図全体を書き出した画像" width="320"></a></td>
    </tr>
    <tr><td colspan="2" align="center">画像をクリックすると、原寸大で表示されます。</td></tr>
  </tbody>
</table>

## 対応環境

- Windows 11
- AreMap264：Minecraft Java Edition 26.3、26.4、26.4.1の正式版で保存したワールド
- AreMap263：Minecraft Java Edition 26.3で保存したワールド

AreMap264では、それ以外の26.x系列の正式版も、警告を確認して同意した場合に暫定的に読み込めることがあります。地図の正確性は保証されず、ディスクキャッシュを使用しないため読み込みに時間がかかる場合があります。<br>
スナップショット版、バージョンを判定できないワールド、26.x系列以外のワールドデータは読み込めません。

## ダウンロード

### AreMap264 Ver.1.0.0

Minecraft Java Edition 26.3、26.4、26.4.1の正式版に対応しています。

ダウンロード前に[AreMap264の利用条件](LICENSE.txt)をご確認ください。以下のリンクからダウンロードすることにより、利用条件に同意したものとします。

※AreMap264のリンクは正式公開後に利用できます。

- **［[セットアップ版（EXE）](https://github.com/Nikukiu-Systems/AreMap/releases/download/264-v1.0.0/AreMap264-1_0_0-Setup.exe)］**
- **［[ポータブル版（ZIP）](https://github.com/Nikukiu-Systems/AreMap/releases/download/264-v1.0.0/AreMap264-1_0_0.zip)］**
- [同梱ソフトウェアの対応ソース](https://github.com/Nikukiu-Systems/AreMap/releases/download/264-v1.0.0/AreMap264-1_0_0-ThirdPartySources.zip)

### AreMap263 Ver.1.0.0

Minecraft Java Edition 26.3に対応しています。

ダウンロード前に[AreMap263の利用条件](https://github.com/Nikukiu-Systems/AreMap/blob/263-v1.0.0/LICENSE.txt)をご確認ください。以下のリンクからダウンロードすることにより、利用条件に同意したものとします。

#### セットアップ版（EXE）<span style="color: red; font-weight: normal;">オススメ！</span>

画面の案内に従ってインストールする形式です。任意の場所にインストールできます。<br>
デスクトップに起動用ショートカットを作成します。

**［[ダウンロード](https://github.com/Nikukiu-Systems/AreMap/releases/download/263-v1.0.0/AreMap263-1_0_0-Setup.exe)］**

#### ポータブル版（ZIP）

インストール不要。お好みのフォルダに展開して使用できます。

**［[ダウンロード](https://github.com/Nikukiu-Systems/AreMap/releases/download/263-v1.0.0/AreMap263-1_0_0.zip)］**

- ※どちらも機能は同じです。日本語・英語に対応しています。<br>
- ※どちらの配布形式も、アプリ独自の設定をWindowsのレジストリに書き込みません。

同梱している第三者ソフトウェアの対応ソースコードは、GitHub Releasesで公開しています。<br>
過去のバージョンやリリース情報についても、**［[GitHub Releases](https://github.com/Nikukiu-Systems/AreMap/releases)］** をご覧ください。

## 公式サイト・取扱説明書

使い方や取扱説明書、製品情報は[公式製品ページ](https://nsys.studiol.co.uk/software/aremap.html)をご覧ください。

## 利用条件・同梱ソフトウェアのライセンス

利用条件は、[AreMap264](LICENSE.txt)または[AreMap263](https://github.com/Nikukiu-Systems/AreMap/blob/263-v1.0.0/LICENSE.txt)の該当する版をご確認ください。地図画像を公開・掲載する際は、画像内の透かしを残してください。

同梱する第三者ソフトウェアには、それぞれのライセンスが適用されます。対応ソースは各版のGitHub Releasesから入手できます。<br>ライセンスと通知文書は配布物内の `THIRD-PARTY-SOURCES.txt` および `runtime-portable/legal/` をご確認ください。

## バイオーム名の出典

バイオームの日本語表示名は、[Minecraft Wiki 日本語版「バイオーム」](https://ja.minecraft.wiki/w/バイオーム#バイオームID)のJava EditionのバイオームID一覧を参考にしています。

## 開発元

[にくきぅSYSTEMs / Nikukiu-SYSTEMs](https://nsys.studiol.co.uk/)
