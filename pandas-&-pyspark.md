[[_TOC_]]

# このページ
前提：python環境
Dataframeのについてのメモ  
よくあるdataframe操作・成形について、pandasとpysparkでの例を書き留める  
(個人でも仕事でも参照できるように公開設定とする）  
(よって書く内容に注意すること)  

# 前提
```
import pandas as pd
import numpy as np

from time inport time
from datetime import date, datetime, timedelta
```



# コード

## 例 [](========================================================================)

### pandas⇔sparkの変換
pandasをsparkに  
`sdf = spark.createDataFrame(pdf)`   

sparkをpandasに  
`pdf = sdf.toPandas()`  

## DataFrame作成 [](========================================================================)

### サンプルを作成
spark  
```
sample_sdf = (
  spark.createDataFrame([
    ['aaa', '20200401'],
    ['bbb', '20200503']
  ],['id', 'ymd'])
)
```

pandas
```
pdf = pd.DataFrame({
        'A':[11,12,13],
        'B':[21,22,23],
        'C':[31,32,33],
      })
pdf.index=['one','two','thr']
```

## ファイル操作 [](========================================================================)

### CSVをinput
spark  
`sdf = spark.read.csv(input_dir + 'data.csv', header=True, encoding='shift_jis')`  
pandas  
`pdf = pd.read_csv(input_dir + 'data.csv', encoding='shift_jis')`  

### excelをinput
pandas  
openpyxlとxlrdのライブラリが必要 `pip install openpyxl` `pip install xlrd`  
`pdf = pd.read_csv(input_dir + 'data.xlsx', sheet_name=0, encoding='shift_jis')`

### CSVをoutput
spark  
`sdf.write.mode('overwrite').csv(file_dir + file_name, header=True, encoding='shift-jis')`  
pandas  
`pdf.to_csv(file_dir + file_name, index=False, encoding='shift-jis')`  

## カラム操作 [](========================================================================)

### カラム名変更
pandas    
`pdf = pdf.rename(columns={'old_1':'new_1', 'old_2':'new_2'})`    
spark  
`sdf.withColumnRenamed('old', 'new')`  
pandas一括変更  
`pdf.columns = ['new_name_1', 'new_name_2', 'new_name_3']`
spark一括変更  
`sdf.toDF('new_name_1', 'new_name_2', 'new_name_3')` 

### カラム選択、整理
spark  
`sdf.select('colC', 'colA')`   
pandas  
`pdf = pdf[['colC', 'colA']]`

### Null埋め
pandas  
`pdf = pdf.fillna({'colA':'XXX', 'colB':0})`  
spark    
`sdf.fillna(0, subset=['colA', 'colB'])` 

## カラム追加 [](========================================================================)

### 同じ値を入れる
pandas  
`pdf['col_name'] = 0`  
spark  
`sdf.withColumn('col_name', F.lit(0))`

### 計算値を入れる
spark  
`sdf.withColumn('col_odd', F.col('A') %% 2)`  
他カラムと計算 `sdf.withColumn('rate', F.col('A') / F.col('B'))`  
型変更 `sdf.withColumn('str', F.col('A').cast('string'))`  

### Nullを入れる
spark  
`sdf.withColumn('col_name', F.lit(None))`  
pandas  
`pdf['col_name'] = np.nan` 

### 集計値を入れる
こちらも参照：[window関数のtips](https://github.com/tempoxy/code_wiki/wiki/window%E9%96%A2%E6%95%B0%E3%81%AEtips)  
spark  
`sdf.withColumn('col_min', F.min('A').over(Window.partitionBy(F.col('B')).orderBy(F.col('B'))))`  
Window.partitionBy({指定なし})とするとその列全体の集計値を取得できる  


### 条件式で場合分け
pandas  
`pdf.loc[df['XXX'] % 2 == 0, 'col_name'] = 'even'`  
spark  
```
# 先のwhenが優先
sdf.withColumn('col_name', 
  F.when(F.col('xxx') > 9, 2)
   .when(F.col('xxx') > 0, 1)
   .otherwise(0)
)
```

## 自作関数を使用 [](========================================================================)
spark
```
@F.UDF(StringType())
def sample_function(x, y):
  return x + y
```
```
sdf.withColumn('new_col', sample_function(F.col('colA'), F.col('colB')))
```
## 結合 [](========================================================================)
こちらも参照：[データフレーム結合のtips](https://github.com/tempoxy/code_wiki/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%83%95%E3%83%AC%E3%83%BC%E3%83%A0%E7%B5%90%E5%90%88%E3%81%AEtips)
### マートを横に結合
spark  
`sdf_A.join(sdf_B, on='colA', how='inner')`  
howには`inner` `outer` `left`など  
pandas  
`pdf_A.merge(pdf_B, on='colA', how='inner')`または  
`pdf = pd.merge([pdf_A, pdf_B], on='colA', how='inner')`


### マートを縦に連結
spark  
`sdf_A.unionByName(sdf_B)`  
pandas  
`pdf = pd.concat([pdf_A, pdf_B])`  
`pdf = pd.concat([pdf_A, pdf_B], axis=1)`とすると横にそのまま連結する  

## 日時系あれこれ [](========================================================================)
### 文字列→timestamp
`datetime.strptime('2021010117', '%Y%m%d%H')`
### timestamp→文字列
`datetime.strftime(datetime, '%Y%m')`
### 文字列カラム→timestampカラム
spark  
`sdf.withColumn('dttm', F.to_timestamp('str_ymd_col', 'yyyyMMdd'))`   
### timestampカラム→文字列カラム
spark  
`sdf.withColumn('ym', F.date_format('dttm_col', 'yyyy/MM'))`
### timestampカラム→dayカラム
`sdf.withColumn('date', F.to_date('dttm_col'))`

## 条件式 [](========================================================================)
### カラムの数値に条件式
sprark
等しい：`F.col(‘A’) == ‘aaa’`  
等しくない：`F.col(‘A’) != ‘aaa’`  
Nullである：`F.col(‘A’).isNull()`  
Nullでない：`F.col(‘A’).isNotNull()`  
List内にある：`F.col(‘A’).isin(List1)` 
## 絞り込み[](========================================================================)
### カラム名で絞り込み


### 条件式で行を絞り込み
spark  
`sdf.filter({条件式})`  
`sdf.where({条件式}) `でも可  
この条件式はSQL構文で書かれた条件式の文字列でも構わない。  
`sdf.where(‘id == “abc”’)`  
### 行数で絞り込み
spark  
sdf.limit({行数})

### 行をランダムサンプリング
spark  
`sdf.sample({サンプリング割合}, seed={ランダムシード})`  
ランダムで上からサンプリングしていくので、順番は変わらない  
ランダムで分割  
`sdf1, sdf2, sdf3 = sdf.randomSplit([0.1, 0.1, 0.8])`

### 行数で絞り込み
spark  
sdf.limit({行数})

  
## 並び替え(ソート) [](========================================================================)
spark  
`sfd.sort('colA', F.col('colB').desc())`  
pandas  
`pdf = pdf.sort_values(by=['colA', 'colB'], ascending=[True, False])`

### シャッフル
spark  
`sfd.sort(F.rand(seed={ランダムシード}))`  

## 重複チェック／削除 [](========================================================================)
spark  

pandas
重複している部分のチェック  
`pdf[pdf.duplicated(subset=['colA', 'colB'], keep=False)]`  
デフォルトの引数は`keep=first`で、重複の最初の行が重複とはみなされないので注意

