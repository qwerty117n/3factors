# 日本版Fama-French 3ファクターモデル：SMB・HMLプロキシ候補と妥当性評価

---

## 市場ファクター（Rm − Rf）

| 用途 | Ticker / 指数 |
|---|---|
| 市場リターン | `TPX Index`（TOPIX） または `NKY Index`（日経225） |
| 無リスク金利 | `GJGB3 Index`（日本国債3ヶ月）または `JYDR1T Index`（無担保コール翌日物） |

> 学術用途なら**TOPIX**が時価総額加重で最も標準的。

---

## SMB（Small Minus Big）プロキシ

### 1. TOPIX Small − TOPIX Large70

| | Ticker |
|---|---|
| Small | `TPXSM Index` |
| Large | `TPX70 Index` |

**構築方法**
```
SMB = TPXSM Index リターン − TPX70 Index リターン
```

**なぜプロキシになりうるか**
- 同一指数ファミリー内でサイズのみを分離しているため、セクター・市場構造の差異が小さく、純粋なサイズ効果を捉えやすい
- TOPIX全体を母集団とするため、日本株ユニバースとの整合性が高い
- 年1回（6月末）リバランスで、FFの年次再構成と方法論が近い

**なぜプロキシになりえないか**
- FFのSMBは**時価総額中央値で上下50%に2分割**するが、TOPIX SmallはTOPIX全体の下位約80%銘柄を含む広義の小型区分であり、カットオフが大きくずれる
- Large70はTOPIX上位70銘柄のみで、FF的な「大型」定義（上位50%）よりはるかに狭い
- 結果として**SMBスプレッドが過大**に計測される傾向がある

---

### 2. Russell/Nomura Small Cap − Russell/Nomura Total Market

| | Ticker |
|---|---|
| Small | `RNSML Index` |
| Total | `RNTOT Index` |

**構築方法**
```
SMB = RNSML Index リターン − RNTOT Index リターン
```

**なぜプロキシになりうるか**
- Russell方式は時価総額ランクによる機械的な分割であり、FFの構成ロジックに概念的に近い
- Total Marketを基準とするため、ロング・ショートの差分がユニバース全体に対するサイズ効果を反映する

**なぜプロキシになりえないか**
- Russell/Nomura Smallのカットオフは時価総額下位**約10%**であり、FFが想定する小型（下位50%）とは定義が根本的に異なる
- 流動性フィルターが厳しく、真のマイクロキャップが除外されるため、小型株効果が過小評価される
- 指数自体のヒストリーが短く（1990年代以降）、長期バックテストに制約がある

---

### 3. NEXT FUNDS 野村小型株 ETF（1582）

| | Ticker |
|---|---|
| ETF | `1582 JT Equity` |

**なぜプロキシになりうるか**
- 実際に投資可能なビークルであり、摩擦コスト込みのリターンが得られる
- 日次データが取得しやすい

**なぜプロキシになりえないか**
- ETFは**分配金・信託報酬・流動性プレミアム・トラッキングエラー**を含むため、純粋なファクターリターンではなくなる
- ショートレッグ（大型）が存在しないため、SMBそのものではなくロングオンリーの小型エクスポージャーに過ぎない
- 学術的なファクターモデルの説明変数には**原則として不適切**

---

## HML（High Minus Low）プロキシ

### 1. TOPIX Value − TOPIX Growth

| | Ticker |
|---|---|
| Value | `TPXV Index` |
| Growth | `TPXG Index` |

**構築方法**
```
HML = TPXV Index リターン − TPXG Index リターン
```

**なぜプロキシになりうるか**
- 分類基準が**PBR単一指標**であり、FFのHML（Book-to-Market比率による分類）に最も概念的に近い
- 同一ユニバース内の分割であるため、市場ベータや業種構成の差異が相対的に小さい
- データヒストリーが長く（1990年代〜）、学術的バックテストに耐えうる

**なぜプロキシになりえないか**
- TOPIXのバリュー/グロース分類は構成銘柄を**重複なく2分割**するが、FFは上位30%（High）・下位30%（Low）の**中間40%を除外**するため、ポートフォリオの純粋度が低い
- PBR一本足の分類は、FFが想定するBook-to-Market比率（簿価時価比率）と会計基準の差異（日本基準 vs US GAAP）により数値が一致しない
- 年1回リバランスのタイミングが市場実態とずれると、一時的にバリュー・グロースの中間的銘柄が混入する

---

### 2. MSCI Japan Value − MSCI Japan Growth

| | Ticker |
|---|---|
| Value | `MXJPV Index` |
| Growth | `MXJPG Index` |

**構築方法**
```
HML = MXJPV Index リターン − MXJPG Index リターン
```

**なぜプロキシになりうるか**
- MSCIのバリュースコアはPBR・PER・配当利回りの複合指標で構成されており、**バリュー株の多面的な性質**を捉える
- グローバル機関投資家が広く使用しており、ファクターとしての市場への影響力が現実に存在する
- 半年次リバランスにより、銘柄の特性変化への追随が速い

**なぜプロキシになりえないか**
- FFのHMLは**PBRのみ**で定義されるが、MSCIバリューは複合スコアであるため、HMLとは異なるファクターを部分的に内包している（バリューとクオリティが混在するリスク）
- Value/Growthへの分類スコアの配分比率が非開示部分もあり、再現性・透明性に劣る
- 半年リバランスによって**短期モメンタム効果が混入**し、HMLとモメンタムファクターの識別が困難になる

---

### 3. Russell/Nomura Value − Russell/Nomura Growth

| | Ticker |
|---|---|
| Value | `RNVAL Index` |
| Growth | `RNGRO Index` |

**構築方法**
```
HML = RNVAL Index リターン − RNGRO Index リターン
```

**なぜプロキシになりうるか**
- 国内系指数のため、日本の会計慣行・企業構造（持合い株式など）を反映した分類になっている
- 野村證券の日本株研究との連続性があり、国内学術研究での採用実績がある

**なぜプロキシになりえないか**
- 分類基準にPBRに加えて**予想EPS成長率**が使われており、FFの純粋なBook-to-Market定義から乖離する
- バリュー/グロースのオーバーラップゾーン処理が独自方式であり、ロング・ショートの純粋なスプレッドが計算しにくい
- 指数のヒストリーが限られており、1990年代初頭のバブル崩壊局面をカバーできない場合がある

---

## スマートβ系ETF（参考）

| 銘柄 | コード | Bloomberg Ticker | 用途 |
|---|---|---|---|
| NEXT FUNDS 野村小型株 | 1582 | `1582 JT Equity` | SMBロングレッグ参考 |
| NEXT FUNDS TOPIX-17 バリュー | 1615 | `1615 JT Equity` | HMLロングレッグ参考 |
| iShares MSCI Japan Small-Cap | — | `DXJS US Equity` | SMB大型比較用 |
| iShares MSCI Japan Value | — | `EWJV US Equity` | HMLロングレッグ参考 |

> ETFは学術的ファクター変数としては**原則不適切**（コスト・トラッキングエラー含む）。感応度分析や実務的実装の参照に留めること。

---

## プロキシ選択の判断軸まとめ

| プロキシ | FF定義への近さ | データ長 | 透明性 | 学術採用実績 |
|---|:---:|:---:|:---:|:---:|
| TOPIX Small/Large70（SMB） | △ | ○ | ○ | ○ |
| RN Small/Total（SMB） | △ | △ | ○ | △ |
| TOPIX Value/Growth（HML） | ○ | ○ | ○ | ◎ |
| MSCI Japan Value/Growth（HML） | △ | ○ | △ | △ |
| RN Value/Growth（HML） | △ | △ | ○ | △ |

---

## 検証方法：Ken Frenchデータとの相関確認

Bloombergで構築したプロキシの妥当性は、**Ken Frenchのウェブサイトで公開されているJapanファクターデータ**をベンチマークとして、相関係数・ベータを確認することで検証できる。相関が**0.85を下回る場合**は、プロキシとしての妥当性に疑義が生じると考えるのが一般的。

また、Bloomberg独自のファクターデータ（`BFCTR`系）との比較も有効。`FLDS`コマンドで `FACTOR_` プレフィックスのフィールドを確認すること。

**参照データソース：**
[Kenneth R. French - Data Library（Japan Factors）](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html)
