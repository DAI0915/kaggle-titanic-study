# Titanic Survival Prediction

Titanic データセットを用いて、生存予測を行ったプロジェクトです。  
特徴量作成を行い、ロジスティック回帰・ランダムフォレスト・LightGBM の性能を比較しました。

## 使用した特徴量
- Pclass
- Sex
- Embarked
- FamilySize
- Title
- AgeBand
- FareBand

## 比較したモデル
- Logistic Regression
- Random Forest
- LightGBM

## 結果
- 提出結果では Random Forest が最も高い精度
- 交差検証では LightGBM が高い精度
- LightGBM は過学習の可能性があると考察

## 学び
- 小規模表形式データでは、複雑なモデルが必ずしも本番性能で優れるとは限らない
- 交差検証結果と実際の提出結果が一致しない場合がある
