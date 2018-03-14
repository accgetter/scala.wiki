# Skinny-ORM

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

# [SkinnyMapper](https://github.com/skinny-framework/skinny-framework/blob/master/orm/src/main/scala/skinny/orm/SkinnyMapper.scala) 



Skinny ORM mapperの実装で一番基本的なトレイト

プライマリキーは1つでlong型の数値である前提

Entity case class と mapper オブジェクトはペアで下記のように実装します。
```
// create member table
sql"create table member (id serial, name varchar(64), created_at timestamp)".execute.apply()

// When you're trying on the Scala REPL, use :paste mode
case class Member(id: Long, name: Option[String], createdAt: DateTime)
object Member extends SkinnyMapper[Member] {
  override lazy val defaultAlias = createAlias("m")
  override def extract(rs: WrappedResultSet, n: ResultName[Member]): Member = new Member(
    id        = rs.get(n.id),
    name      = rs.get(n.name),
    createdAt = rs.get(n.createdAt))
}
```

下記のように検索やクエリ実行ができます。
```
val member: Option[Member] = Member.findById(123)
val members: Seq[Member] = Member.where('name -> "Alice").apply()
```

