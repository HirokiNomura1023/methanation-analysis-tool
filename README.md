# メタネーション解析ツール

CO<sub>2</sub>メタネーション実験のデータ解析ツール。ブラウザで `index.html` を開くだけで使える（インストール不要、オフラインで動作）。

## 機能

| タブ | 内容 |
|---|---|
| 温度依存性 | 各温度で複数回測った出口流量と GC ピーク面積から、CO<sub>2</sub>転化率・CH<sub>4</sub>選択率・CO選択率・CH<sub>4</sub>収率・H<sub>2</sub>転化率・炭素収支の平均 ± 標準偏差を計算し、平衡転化率と比較 |
| 耐久試験 | 一定温度での経時データから、転化率の推移・活性維持率・劣化速度（直線近似の傾き）を評価 |
| 平衡計算 | 温度・圧力・H<sub>2</sub>/CO<sub>2</sub>比に対する平衡転化率・選択率・組成 |
| 検量線 | GC A / GC B の検量線（H<sub>2</sub>・Air・CO・CH<sub>4</sub>・CO<sub>2</sub> の傾き・切片） |

温度依存性・耐久試験のグラフは、CO<sub>2</sub>転化率・CH<sub>4</sub>選択率・CH<sub>4</sub>収率を1枚に重ねて表示できる（白黒でも区別できるマーカーと線種）。平衡転化率の線は「平衡線あり / なし」で表示を切り替えられる。

すべての画面から Excel（.xlsx）に書き出せる。転化率・平均・標準偏差などは Excel の数式で入るので、Excel 側で値を直すと再計算される。

## ほかのアプリ（1ファイルで動く）

| ファイル | 内容 | ほかの置き場所 |
|---|---|---|
| `methanation-equilibrium.html` | メタネーション平衡計算（温度・圧力・H<sub>2</sub>/CO<sub>2</sub>比・希釈率から平衡転化率・CH<sub>4</sub>選択率・組成を計算。計算式の欄つき） | アーティファクト「メタネーション平衡計算」、デスクトップ「メタネーション平衡計算.html」 |
| `janaf-free-energy.html` | JANAF 自由エネルギー計算（NIST-JANAF 表の txt を読み込み、反応の Δ<sub>r</sub>G°・Δ<sub>r</sub>H°・Δ<sub>r</sub>S°・K° を温度の関数として計算・作図。計算式の欄つき） | デスクトップ「JANAF_自由エネルギー計算.html」 |

この2つはダブルクリックでブラウザで開けば使える。平衡計算の Excel 書き出しは ExcelJS をネットから読み込むので、オンラインで使うこと。

3か所（アーティファクト・デスクトップ・このリポジトリ）は同じ中身にそろえて更新する。

## 使い方

1. `index.html` を Google Chrome または Microsoft Edge で開く
2. 「検量線」タブで、使う GC の検量線を入力する
3. 「温度依存性」または「耐久試験」タブで、反応条件（CO<sub>2</sub>・H<sub>2</sub> 流量、触媒質量、圧力など）を入力する
4. 入力値（ピーク面積 / mol%）、使う GC（A / B）、規格化（あり / なし）を選ぶ
5. 測定データ表に、出口流量 [mL/min] と H<sub>2</sub>・Air・CO・CH<sub>4</sub>・CO<sub>2</sub> のピーク面積を入れる（Excel からまとめて貼り付けも可）
6. 「Excel (.xlsx) に書き出す」で保存する

フォルダごとコピーして使うこと（`lib/exceljs.min.js` がないと Excel 書き出しが動かない）。

## 計算式（流量法）

- 換算：y<sub>i</sub> [%] = 傾き × 面積 + 切片（または 面積 = 傾き × 濃度 + 切片）。面積 0 は 0 %
- 規格化：y<sub>i</sub>′ = y<sub>i</sub> × 100 / Σy（H<sub>2</sub>・Air・CO・CH<sub>4</sub>・CO<sub>2</sub> の合計）
- F<sub>i,out</sub> = F<sub>out</sub> × y<sub>i</sub> / 100
- CO<sub>2</sub>転化率 X = (F<sub>CO2,in</sub> − F<sub>CO2,out</sub>) / F<sub>CO2,in</sub>
- CH<sub>4</sub>選択率 S = F<sub>CH4,out</sub> / (F<sub>CO2,in</sub> − F<sub>CO2,out</sub>)
- CH<sub>4</sub>収率 Y = F<sub>CH4,out</sub> / F<sub>CO2,in</sub>
- H<sub>2</sub>転化率 = (F<sub>H2,in</sub> − F<sub>H2,out</sub>) / F<sub>H2,in</sub>
- 炭素収支 = (F<sub>CO2</sub> + F<sub>CH4</sub> + F<sub>CO</sub>)<sub>out</sub> / F<sub>CO2,in</sub>
- 平衡転化率：理想気体・気相のみ・炭素析出なし。Sabatier 反応と逆シフト反応の同時平衡（物質収支・平衡定数・前提の式は「平衡計算」タブ下部の「計算の前提と計算式」に記載、クリックで開閉）

## 注意

- 入力データはブラウザ内（localStorage）にだけ保存される。PC やブラウザ間では共有されないので、結果は Excel に書き出して保存すること
- 出口流量はそのまま計算に使う。流量計と MFC の基準温度が違うと炭素収支が 100 % からずれる

## 出典・ライセンス

- 熱力学データ：NIST Chemistry WebBook, SRD 69（Shomate 式） https://webbook.nist.gov/chemistry/
- 転化率などの定義：出典なし（触媒反応実験で一般的に使われる定義）
- Excel 書き出し：[ExcelJS](https://github.com/exceljs/exceljs) 4.4.0（MIT License、`lib/LICENSE_exceljs.txt`）
