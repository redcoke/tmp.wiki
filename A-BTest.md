## ABテスト

### ABテストとは

- 2つある選択肢のうち、どちらがより良い結果をもたらすことができるのかを見極めること
- 選択肢とは通常、異なるデザインやコンテンツにおける違いを指し、テストの最終目的は、特定のページへのアクセス数などを増やすこと

### 有意性

| パターン| 結果(CVR) |
| :----: | :----: | :----: |
| A | 80% (40 / 50) |
| B | 90% (45 / 50) |
| 計 | 85% (85 / 100) |

この結果でAよりBが優れていると決定してよいのかを統計上で判断するのが、有意性検定というもの。
A/Bテストを行う上で、最も陥りやすいミスは、実績値をそのまま優劣の判定基準としてしまうことである。
テストを行った期間・回数において、たまたまその結果になったという「偶然」の可能性を排除し、テスト結果が必然（今後も同じような結果になる）にする必要がある。

よくあるのは、統計学の検定方法「カイ二乗検定」「G検定」「Z検定」などを利用する方法。

### 有意水準
間違えてしまうことを許容できる水準を有意水準と呼ぶ。統計学では5%か1%を多く使う。
裏返せば、有意水準が5%であれば20回に1回、1%であれば100回に1回は誤判定をします。


#### Z検定

標本の平均と母集団の平均とが統計学的にみて有意に異なるかどうかを検定する方法である。


### link

- 尤度比検定（ゆうどひ検定）  
https://ja.wikipedia.org/wiki/%E5%B0%A4%E5%BA%A6%E6%AF%94%E6%A4%9C%E5%AE%9A

- G検定  
https://ja.wikipedia.org/wiki/G%E6%A4%9C%E5%AE%9A

- Z検定  
https://ja.wikipedia.org/wiki/Z%E6%A4%9C%E5%AE%9A

- カイ二乗検定  
https://ja.wikipedia.org/wiki/%E3%82%AB%E3%82%A4%E4%BA%8C%E4%B9%97%E6%A4%9C%E5%AE%9A

- ABテスト  
https://ja.wikipedia.org/wiki/A/B%E3%83%86%E3%82%B9%E3%83%88

- 知っておくべきモバイルA/Bテストの用語集42  
http://postd.cc/42-mobile-ab-testing-terms-you-need-to-know/

- ABテストの適切な「見切り」はいつなのか？【入門編】  
http://marketing.leverages.jp/post/104748575114/analytics-abtest1

- その結果は本当に正しい？A/Bテストの結果に検定が必要なわけとは  
https://promonista.com/abtest-result/

- 直帰率が0.5%改善したよ！→誤差では？→検定しましょう  
http://murak.net/post/statistics/665

- A/Bテスト データ解釈用ツール A/B test interpreter  
http://web-analytics-or-die.org/abtest/







