# このページ
Dataframeのについてのメモ  
よくある操作・成形について、pandasとpyspark_dataframeでの例を書き留める  
(個人でも仕事でも参照できるように公開設定とする）  
(よって書く内容に注意すること)  

# 前提
```
import pandas as pd
```

# コード

## 例
### pandas⇔sparkの変換
pandasをsparkに  
`sdf = spark.createDataFrame(pdf)`   

sparkをpandasに  
`pdf = sdf.toPandas()`  

## DataFrame作成
### サンプルを作成
```
pdf = pd.DataFrame({
        'A':[11,12,13],
        'B':[21,22,23],
        'C':[31,32,33],
        index=['one','two','thr']
      })
```

## カラム操作
### Rename
pandas    
``  
spark    
``  

## 時間操作

## 条件式

## 並び替え(ソート)






