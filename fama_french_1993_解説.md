# Fama & French (1993) 原論文 解説

**"Common Risk Factors in the Returns on Stocks and Bonds"**  
Eugene F. Fama & Kenneth R. French  
*Journal of Financial Economics*, 33 (1993), pp. 3–56

---

## 目次

1. [論文の背景・動機（Introduction）](#1-論文の背景動機introduction)
2. [ファクターの構築（Section 2.1.2）](#2-ファクターの構築section-212)
   - [6つのポートフォリオ（2×3ソート）](#ステップ6つのポートフォリオを作る2×3ソート)
   - [SMBの定義](#smb-small-minus-bigの定義)
   - [HMLの定義](#hml-high-minus-lowの定義)
   - [市場ファクター（Rm-Rf）](#市場ファクターrm-rf)
3. [被説明変数（Section 2.2）](#3-被説明変数section-22)
4. [時系列回帰モデル](#4-時系列回帰モデル)
5. [主な結果（Section 4–5）](#5-主な結果section-45)
6. [論文構造まとめ](#6-論文構造まとめ)

---

## 1. 論文の背景・動機（Introduction）

### CAPMへの問題提起

> *"The cross-section of average returns on U.S. common stocks shows little  
> relation to either the market βs of the Sharpe (1964)–Lintner (1965) asset-  
> pricing model or the consumption βs of the intertemporal asset-pricing model  
> of Breeden (1979) and others."*
>
> （Introduction, p.3）

CAPMのβだけでは株式の平均リターンの断面（クロスセクション）をほとんど説明できないことが先行研究で示されていた。一方、理論的根拠がないにもかかわらず、**時価総額（size）・レバレッジ・E/P・BE/ME（簿価時価比率）** といった変数が実証的に説明力を持つことが知られていた。

先行研究として論文中で言及されているもの：

| 変数 | 先行研究 |
|---|---|
| Size (ME) | Banz (1981) |
| Leverage | Bhandari (1988) |
| E/P | Basu (1983) |
| BE/ME | Rosenberg, Reid, and Lanstein (1985) |

### Fama & French (1992a) からの発展

> *"Fama and French (1992a) study the joint roles of market β, size, E/P,  
> leverage, and book-to-market equity in the cross-section of average stock  
> returns. They find that used alone or in combination with other variables,  
> β has little information about average returns... The bottom-line result is  
> that two empirically determined variables, size and book-to-market equity,  
> do a good job explaining the cross-section of average returns on NYSE, Amex,  
> and NASDAQ stocks for the 1963–1990 period."*
>
> （Introduction, p.4）

### 本論文の3つの拡張

> *(a) We expand the set of asset returns to be explained... include U.S.  
> government and corporate bonds as well as stocks.*
>
> *(b) We also expand the set of variables used to explain returns... extend  
> the list to term-structure variables.*
>
> *(c) Perhaps most important, the approach to testing asset-pricing models is  
> different... This paper uses the time-series regression approach of Black,  
> Jensen, and Scholes (1972).*
>
> （Introduction, p.4–5）

**ポイント：** Fama-MacBethの「横断面回帰」から「時系列回帰」に変えたことが、この論文の方法論上の核心。切片（アルファ）がゼロかどうかでモデルを評価できる。

### 主要結果の要約

> *"Our main results are easy to summarize. For stocks, portfolios constructed  
> to mimic risk factors related to size and BE/ME capture strong common  
> variation in returns, no matter what else is in the time-series regressions...  
> the intercepts from three-factor regressions that include the excess market  
> return and the mimicking returns for size and BE/ME factors are close to 0."*
>
> （Introduction, p.5）

---

## 2. ファクターの構築（Section 2.1.2）

### 株式ファクター構築の動機

> *"Although size and book-to-market equity seem like ad hoc variables for  
> explaining average stock returns, we have reason to expect that they proxy  
> for common risk factors in returns. In Fama and French (1992b) we document  
> that size and book-to-market equity are related to economic fundamentals."*
>
> （Section 2.1.2, p.7）

サイズとBE/MEが「場当たり的な変数」ではなく、**経済的ファンダメンタルズと結びついたリスクファクターのプロキシ**であるという理論的背景を示している。

- 高BE/ME（割安株）→ 低収益性が長期持続する企業（財務的苦境リスク）
- 小型株 → 1980年代の景気後退時に大型株が経験しなかった長期的収益低迷

---

### ステップ：6つのポートフォリオを作る（2×3ソート）

> *"In June of each year t from 1963 to 1991, all NYSE stocks on CRSP are  
> ranked on size (price times shares). The median NYSE size is then used to  
> split NYSE, Amex, and (after 1972) NASDAQ stocks into two groups, small  
> and big (S and B). Most Amex and NASDAQ stocks are smaller than the NYSE  
> median, so the small group contains a disproportionate number of stocks  
> (3,616 out of 4,797 in 1991)."*
>
> （Section 2.1.2, p.8）

> *"We also break NYSE, Amex, and NASDAQ stocks into three book-to-market  
> equity groups based on the breakpoints for the bottom 30% (Low), middle  
> 40% (Medium), and top 30% (High) of the ranked values of BE/ME for  
> NYSE stocks."*
>
> （Section 2.1.2, p.8）

**2×3ソートの図解：**

```
              Low BE/ME    Mid BE/ME    High BE/ME
              (底30%)      (中40%)      (上30%)
Small (S)  |   S/L      |    S/M     |    S/H    |
Big   (B)  |   B/L      |    B/M     |    B/H    |
```

各ポートフォリオの月次リターンは**時価総額加重平均（value-weighted）**。毎年7月〜翌年6月の1年間保有し、翌年6月末に再構築。

**なぜNYSEの分位点を使うのか？**  
AmexやNASDAQには小型株が多く、全銘柄で分位点を計算すると偏りが生じる。NYSE銘柄のみで分位点を定め、全市場に適用することで偏りを避ける。

**BE（簿価純資産）の定義：**

> *"We define book common equity, BE, as the COMPUSTAT book value of  
> stockholders' equity, plus balance-sheet deferred taxes and investment tax  
> credit (if available), minus the book value of preferred stock."*
>
> （Section 2.1.2, p.8）

**サバイバルバイアス対策：**

> *"to avoid the survival bias inherent in the way COMPUSTAT adds firms to  
> its tapes, we do not include firms until they have appeared on COMPUSTAT  
> for two years."*
>
> （Section 2.1.2, p.9）

---

### SMB (Small Minus Big) の定義

> *"SMB (small minus big), meant to mimic the risk factor in returns related  
> to size, is the difference, each month, between the simple average of the  
> returns on the three small-stock portfolios (S/L, S/M, and S/H) and the  
> simple average of the returns on the three big-stock portfolios (B/L, B/M,  
> and B/H). Thus, SMB is the difference between the returns on small- and  
> big-stock portfolios with about the same weighted-average book-to-market  
> equity."*
>
> （Section 2.1.2, p.9）

$$\text{SMB} = \frac{1}{3}(S/L + S/M + S/H) - \frac{1}{3}(B/L + B/M + B/H)$$

**なぜこの形か？**  
3種類のBE/MEポートフォリオを平均することで、BE/ME効果（バリュー効果）を打ち消し、**純粋なサイズ効果のみ**を取り出せる。

---

### HML (High Minus Low) の定義

> *"HML (high minus low), meant to mimic the risk factor in returns related  
> to book-to-market equity, is defined similarly. HML is the difference, each  
> month, between the simple average of the returns on the two high-BE/ME  
> portfolios (S/H and B/H) and the average of the returns on the two low-BE/ME  
> portfolios (S/L and B/L). The two components of HML are returns on high-  
> and low-BE/ME portfolios with about the same weighted-average size."*
>
> （Section 2.1.2, p.9）

$$\text{HML} = \frac{1}{2}(S/H + B/H) - \frac{1}{2}(S/L + B/L)$$

**なぜこの形か？**  
小型・大型それぞれのポートフォリオを含むことで、サイズ効果を打ち消し、**純粋なバリュー効果のみ**を取り出せる。

**SMBとHMLの独立性の確認：**

> *"As testimony to the success of this simple procedure, the correlation  
> between the 1963–1991 monthly mimicking returns for the size and  
> book-to-market factors is only −0.08."*
>
> （Section 2.1.2, p.9）

SMBとHMLの相関が−0.08とほぼゼロであり、2つのファクターが独立して機能していることが検証されている。

---

### 市場ファクター（Rm-Rf）

> *"our proxy for the market factor in stock returns is the excess market  
> return, RM-RF. RM is the return on the value-weighted portfolio of the  
> stocks in the six size-BE/ME portfolios, plus the negative-BE stocks  
> excluded from the portfolios. RF is the one-month bill rate."*
>
> （Section 2.1.2, p.10）

CAPMの市場超過リターンと同等だが、BE < 0（債務超過）の銘柄も含めた時価総額加重ポートフォリオを使用する。

---

## 3. 被説明変数（Section 2.2）

### 25の株式ポートフォリオ

> *"For stocks, we use excess returns on 25 portfolios, formed on size and  
> book-to-market equity, as dependent variables in the time-series regressions.  
> We use portfolios formed on size and BE/ME because we seek to determine  
> whether the mimicking portfolios SMB and HML capture common factors in  
> stock returns related to size and book-to-market equity. Portfolios formed on  
> size and BE/ME will also produce a wide range of average returns to be  
> explained by competing asset-pricing equations."*
>
> （Section 2.2, p.10）

サイズ×BE/MEで5×5に分割した25ポートフォリオを被説明変数とする。リターンに広い散らばりを持たせることで、モデルの説明力を厳しく検証できる。

**25ポートフォリオの分布（論文 Table 1 より）：**

| | Low BE/ME | 2 | 3 | 4 | High BE/ME |
|---|---|---|---|---|---|
| Small | 平均時価総額 最小、銘柄数 最多 | … | … | … | … |
| … | … | … | … | … | … |
| Big | 平均時価総額 最大、市場全体の約74%を占める | … | … | … | … |

### 債券ポートフォリオ

> *"The set of dependent variables used in the time-series regressions includes  
> the excess returns on two government and five corporate bond portfolios.  
> The government bond portfolios cover maturities from 1 to 5 years and 6 to  
> 10 years. The five corporate bond portfolios, for Moody's rating groups Aaa,  
> Aa, A, Baa, and LG (low-grade, that is, below Baa)."*
>
> （Section 2.2, p.10）

---

## 4. 時系列回帰モデル

各ポートフォリオ $i$ に対して以下の時系列回帰を行う：

$$R_i - R_f = a_i + b_i(R_M - R_f) + s_i \cdot \text{SMB} + h_i \cdot \text{HML} + e_i$$

| 変数 | 意味 |
|---|---|
| $R_i - R_f$ | ポートフォリオiの超過リターン（被説明変数） |
| $R_M - R_f$ | 市場超過リターン（市場ファクター） |
| SMB | サイズファクター |
| HML | バリューファクター |
| $b_i, s_i, h_i$ | 各ファクターへの感応度（ファクターローディング） |
| $a_i$ | 切片（アルファ）：モデルで説明できない超過リターン |

**切片がゼロであることの意味：**

> *"The time-series regressions use excess returns as dependent variables and  
> either excess returns or returns on zero-investment portfolios as explanatory  
> variables. In such regressions, a well-specified asset-pricing model produces  
> intercepts that are indistinguishable from 0."*
>
> （Introduction, p.5）

切片 $a_i \approx 0$ であれば、**モデルが平均リターンをすべて説明できている**と解釈できる（Mertonの資産価格理論に基づく）。

---

## 5. 主な結果（Section 4–5）

### 3ファクターモデルの有効性

> *"for the stock portfolios we examine, the intercepts from three-factor  
> regressions that include the excess market return and the mimicking returns  
> for size and BE/ME factors are close to 0. Thus a market factor and our  
> proxies for the risk factors related to size and book-to-market equity seem  
> to do a good job explaining the cross-section of average stock returns."*
>
> （Introduction, p.5）

3ファクターモデルを使うと25ポートフォリオのアルファがほぼゼロになり、モデルが平均リターンをほぼ完全に説明できることが示された。

### 各ファクターの役割分担

> *"In regressions that also include the size and book-to-market factors, all  
> our stock portfolios produce slopes on the market factor that are close to 1.  
> The risk premium for the market factor then links the average returns on  
> stocks and bills."*
>
> （Introduction, p.5）

3ファクターを揃えると、すべてのポートフォリオで市場ベータが約1に収束する。

**各ファクターの役割：**

| ファクター | 説明する対象 |
|---|---|
| $R_M - R_f$（市場ファクター） | 株式全体と短期国債の差（株式プレミアム全体） |
| SMB | 株式間のサイズ差によるリターン差 |
| HML | 株式間のバリュー・グロース差によるリターン差 |

### 債券への応用

> *"For bonds, the mimicking portfolios for the two term-structure factors  
> (a term premium and a default premium) capture most of the variation in  
> the returns on our government and corporate bond portfolios."*
>
> （Introduction, p.5）

債券については、TERM（期間プレミアム）とDEF（デフォルトプレミアム）の2ファクターが説明力を持つ。株式と債券はTERM・DEFを通じて連動しており、**株式と債券市場は統合されている**ことを示唆する。

---

## 6. 論文構造まとめ

| Section | 内容 | 原文の核心箇所 |
|---|---|---|
| Introduction (pp.3–6) | CAPMの限界と本論文の3つの貢献 | "shows little relation to either the market βs..." |
| Section 2.1.1 (pp.7–8) | 債券ファクター（TERM, DEF）の定義 | "TERM is the difference between the monthly long-term government bond return..." |
| Section 2.1.2 (pp.8–10) | 株式ファクター（SMB, HML, Rm-Rf）の構築 | "In June of each year t..." / "SMB is the difference..." |
| Section 2.2 (pp.10–11) | 被説明変数（25株式ポートフォリオ・7債券ポートフォリオ） | "we use excess returns on 25 portfolios..." |
| Section 3 | 基本統計量（Table 1–2） | 25ポートフォリオの平均リターン・標準偏差 |
| Section 4 | 共変動の説明（R²の検討） | SMB・HMLが時系列変動を捉えること |
| Section 5 | 平均リターンの説明（切片≒0の検証） | "the intercepts...are close to 0" |

---

## 補足：日本株への応用上の注意点

Fama & French (1993) の手法を日本株に適用する場合、以下の点が異なる：

| 項目 | 米国（原論文） | 日本（久保田・竹原 2007 等） |
|---|---|---|
| サイズの分位点 | NYSE中央値 | 東証プライム（旧一部）中央値 |
| BE/MEの分位点 | NYSE 30/40/30% | 東証プライムの30%/70%分位点 |
| リバランス月 | 毎年6月 | 毎年9月（決算期の違いによる） |
| 無リスク金利 | 1ヶ月T-bill | オーバーナイトコールレート |
| データソース | CRSP・Compustat | NEEDS、日経データ等 |

---

*参考文献：*  
Fama, E. F., and K. R. French (1993). "Common risk factors in the returns on stocks and bonds." *Journal of Financial Economics*, 33(1), 3–56.  
久保田敬一・竹原均 (2007).「Fama-Frenchファクターモデルの有効性の再検証」.『現代ファイナンス』22, 3–23.
