# 薬剤シグナル検出の4指標比較

[シグナル検出シミュレーターを開く](https://yukikokubo.github.io/signal-detection-visualizer/)

PRR・ROR・BCPNN・EBGMの違いを、仮想の報告データを用いて学ぶためのインタラクティブなHTML教材です。

## 使い方

- 2×2分割表の報告件数（各セル0〜1億件）を変更するか、6種類のシナリオから選択します。
- 4指標の推定値、区間推定、統計的判定の例を比較します。
- 対象薬の報告割合を変えた場合と、報告割合を固定して報告件数を増やした場合の推定値の変化を比較します。グラフのドットは現在の入力データを示します。
- 各指標の説明、計算方法、参考文献はページ内に記載しています。

## 計算モデル

PRR・RORは対数Wald信頼区間、BCPNNは初期の公表式に基づくICと近似区間、EBGMは固定シードで生成した仮想参照表から推定した2成分ガンマ混合事前分布を使うGPSモデルで計算します。モデルや参照データの前提は教材内で確認できます。

教育目的の仮想データによる計算例です。報告割合やシグナル値から発症率、因果関係、薬剤の安全性の優劣は推定できません。

## ローカルで開く

`index.html` をブラウザで開いてください。HTML・CSS・JavaScriptは1ファイルに含まれており、サーバーや外部ライブラリは不要です。入力データはブラウザ内で処理されます。

## GitHub Pages

リポジトリの Settings → Pages で、公開元を Deploy from a branch、ブランチを main、フォルダを / (root) に設定します。`.nojekyll` は静的HTMLを公開するための設定ファイルです。以後は main に変更をプッシュすると公開ページが更新されます。

[GitHub Pagesの公開元設定](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
