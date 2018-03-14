SkinnyではScalikeJDBCと一緒にビルドされたデフォルトO/R mapperのSkinny-ORMが用意されています。  
どこでも使えるライブラリで、Play2, Scalatra, Liftやその他どんなフレームワークでも使用できます。  
  
'関連付け'が結合クエリによって作られる事で、"N+1 queries"(もう1クエリ作成する必要) を避ける特徴があります。  
  
#belongsTo, #hasOne や #hasMany(Through) '関連付け'は結合クエリに変換されます。   
また、"N+1 queries"によるパフォーマンスを懸念する事もありません。  

さらに、 #byDefault オプションで常に'関連付け'を解決できます。
'関連付け'が不要な場合は、
必要に応じて下記のように#joinsメソッドを使えばいいでしょう。
```
#joins method such as Team.joins(Team.members).findById(123)
```
  
一方、 一つの結合クエリでネストされた全ての属性関連性を解決する事はできません。  
ネストされた関連性を快活するには、 #includes メソッドで検索する必要があります。 

[SkinnyMapper](https://github.com/skinny-framework/skinny-framework/blob/master/orm/src/main/scala/skinny/orm/SkinnyMapper.scala) 
