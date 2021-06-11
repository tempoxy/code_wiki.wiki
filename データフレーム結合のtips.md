# このページ
pandasにおけるmerge、pysparkにおけるjoinについてのメモ  

# 書き方
## 
# 目的別
## すべての要素の掛け合わせのマートを作る（CrossJoin）
`sdfA.crossjoin(sdfB)`

## outer結合で差分チェックを行う
pandas
```
# キー指定なし：すべての共通カラムがキーになる
# how='outer', indicator=True：どちらのマートにあったかわかる、_mergeカラムが追加される
check_pdf = pd.merge(pdf_A, pdf_B, how='outer', indicator=True)
# 両方にある行を消す
check_pdf[check_pdf['_merge'] != 'both']
```

## For文で複数のマートを縦連結する
spark  
```
sdf_list = []
for i in X:
  df = spark.read.csv(i)
  sdf_list.append(df)
sdf_set = reduce(DataFrame.unionByName, sdf_list)
```
