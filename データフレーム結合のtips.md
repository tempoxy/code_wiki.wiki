# このページ
pandasにおけるmerge、pysparkにおけるjoinについてのメモ  

# 書き方
## 
# 目的別
## すべての要素の掛け合わせのマートを作る（CrossJoin）
`sdfA.crossjoin(sdfB)`

## outer結合で差分チェックを行う

## For文で複数のマートを縦連結する
spark  
```
sdf_list = []
for i in X:
  df = spark.read.csv(i)
  sdf_list.append(df)
sdf_set = reduce(DataFrame.unionByName, sdf_list)
```
