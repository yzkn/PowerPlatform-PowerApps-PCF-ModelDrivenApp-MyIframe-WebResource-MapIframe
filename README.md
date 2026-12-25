# PowerPlatform-PowerApps-PCF-ModelDrivenApp-MyIframe-WebResource-MapIframe

Power Apps モデル駆動型アプリのコード コンポーネントを利用して、Web ページを iframe (インライン フレーム) で埋め込むサンプルです。場所の名前と URL を登録すると、フォームに地図が表示されます。

![フォームの画面 (1.0.0.0)](Images/App02.png)

画像は 1.0.0.0 の画面です。1.1.0.0 では、幅と高さを省略でき、地図の上に [新しいタブで開く] のリンクが表示されます。

## 使用するバージョン

新しく導入する場合は、`Solutions/MapIframe_1_1_0_0.zip` を使用してください。

| バージョン | 内容 |
|---|---|
| 1.1.0.0 | 表示できる URL を制限し、幅と高さを省略できるようにしたもの |
| 1.0.0.1 | URL の列の形式を URL に、幅と高さの列を整数に変更したもの |
| 1.0.0.0 | 最初のバージョン。URL の列の形式はテキスト、幅と高さの列は浮動小数点数 |

どのバージョンもアンマネージド ソリューションです。1.1.0.0 を展開したファイルは、`Solutions/src` にあります。

## 構成

| 種類 | 名前 | 用途 |
|---|---|---|
| モデル駆動型アプリ | MapIframe | 場所の登録と地図の表示 |
| テーブル | Location (`ya_Location`) | 場所の名前、URL、幅、高さ |
| ビジネス ルール | URL の確認 | 表示できる URL かどうかを確認する |

コード コンポーネント `ya_YA.MyIframe` は、このソリューションには含まれません。

## 導入手順

次の順序でインポートします。

1. [PowerPlatform-PowerApps-PCF-CanvasApp-MyIframe](https://github.com/yzkn/PowerPlatform-PowerApps-PCF-CanvasApp-MyIframe) の `_Solutions/MyIframeSolution.zip` をインポートします。コンポーネントのバージョンが 1.2.0 以降 (ソリューションのバージョンが 1.1 以降) であることを確認してください。
2. `Solutions/MapIframe_1_1_0_0.zip` をインポートします。
3. アプリを使用するユーザーに、アプリと、Location テーブルを使用できるセキュリティ ロールを割り当てます。

モデル駆動型アプリでは、環境の設定でコード コンポーネントを有効にする必要はありません。

[キャンバスアプリのサンプル](https://github.com/yzkn/PowerPlatform-PowerApps-PCF-CanvasApp-MyIframe-WebResource-MapIframe)も、ソリューションの名前が `MapIframe` です。同じ環境にインポートすると、1 つのソリューションにまとめられます。

### 以前のバージョンからの更新

- 1.0.0.1 からは、1.1.0.0 をインポートして更新します。
- 1.0.0.0 とは、幅と高さの列のデータ型が異なります。上書きで更新せず、データをエクスポートしてから、以前のアプリとテーブルを削除してインポートしてください。

更新すると、許可されていない URL が登録されている行では、地図が表示されなくなります。フォームで編集する場合は、URL を修正するまで保存できません。

## 使い方

1. MapIframe アプリで [Locations] を開き、[新規] を選択します。
2. [Name] に場所の名前を、[URL] に[地理院地図](https://maps.gsi.go.jp/)で場所を表示したときの URL を入力します。
3. 必要に応じて、[Width] と [Height] に大きさをピクセル単位で入力します。省略した場合、幅はフォームに合わせて調整され、高さは 600 になります。

### 表示できる URL を変更する

初期設定では、`https://maps.gsi.go.jp/` で始まる URL だけを登録できます。ほかの Web サイトや、環境に登録した Web リソースを表示する場合は、次の 2 か所を変更します。

- ビジネス ルール [URL の確認]: URL の条件とエラー メッセージ
- Location テーブルのフォーム [情報]: `MyIframe` コンポーネントの `allowedDomains`。複数のドメインはコンマで区切る

ビジネス ルールの範囲は [エンティティ] なので、フォーム以外から登録した場合も URL を確認します。条件には、`https://example.com/` のように、ドメインの後の `/` まで含めてください。`/` がないと、`https://example.com.example.net/` のような別のドメインも登録できます。

## 制限

- 埋め込みを禁止しているサイトは表示できません。
- URL を確認するのは、表示する最初のページだけです。ページの中のリンクやリダイレクトの移動先は確認しません。

---

Copyright (c) 2023 YA-androidapp(https://github.com/yzkn) All rights reserved.
