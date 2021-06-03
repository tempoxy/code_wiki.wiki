SDFを保存する際にparquetととして保存できる  
parquetはその他形式よりもspark処理がしやすい形式?  
中間保存などに向く  

# 保存＆読み込み
保存  
`sdf.write.mode('overwrite').parquet('test_folder')`  
読み込み  
`sdf = spark.read.parquet('test_folder')`


# カラム数値によって分割保存
### 保存時
`sdf.write.mode('overwrite').partitionBy('Col_name').parquet('test_folder')`  
とすることで、test_folder内でさらにフォルダ分割して保存される  
フォルダの形式は`test_folder/Col_name={col_value}`となる  
### 読み込み時  
上記方法で保存したフォルダを読み込む場合、  
`sdf = spark.read.parquet('test_folder')`とするか  
`sdf = spark.read.parquet('test_folder/Col_name={col_value}')`とするかで結果が変わる  

***
```
sample_sdf = (
  spark.createDataFrame([
    ['aaa', '20200401'],
    ['bbb', '20200503']
  ],['id', 'ymd'])
)
sample_sdf.write.mode('overwrite').partitionBy('ymd').parquet('folder')
```

***

```
sample_sdf_read = spark.read.parquet('folder')
```
↓結果  
```
+---+--------+
| id|     ymd|
+---+--------+
|bbb|20200503|
|aaa|20200401|
+---+--------+
```
***
```
sample_sdf_read = spark.read.parquet('folder/ymd=20200503')
```
↓結果  
```
+---+
| id|
+---+
|bbb|
+---+
```

***

partitionByで指定したカラムはマートから消えるが、  
指定フォルダ内に子フォルダがある場合は、そのフォルダ名からカラム名と値を作成した状態で読み込む。 

## 注意
子フォルダのカラム名と同一カラムがある場合、親フォルダから読み込むと子フォルダ名で上書きされるため、読み書き時の方法の混同に注意。