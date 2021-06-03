## よくある集計例  
### spark
Window.partitionBy()とするとその列全体の集計値を取得できる  
最大値 `sdf.withColumn('col_max', F.max('A').over(Window.partitionBy()))`  
個数(Nullを除く) `sdf.withColumn('col_cnt', F.count('A').over(Window.partitionBy()))`  
ユニーク数 `sdf.withColumn('col_unq', F.approx_count_distinct('A').over(Window.partitionBy()))`  
パーセンタイル値  
ひとつ前を所得 `sdf.withColumn('bef', F.lag('B').over(Window.orderBy('C')))`  
ひとつ後を所得 `sdf.withColumn('bef', F.lead('B').over(Window.orderBy('C')))`  
順番に番号を付与: `sdf.withColumn(‘num’, F.row_number().over(Window.partitionBy(‘A’).orderBy(‘B’) )`