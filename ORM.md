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


# [SkinnyCRUDMapper](https://github.com/skinny-framework/skinny-framework/blob/master/orm/src/main/scala/skinny/orm/SkinnyCRUDMapper.scala)

プライマリキーは1つでlong型の数値である前提  
SkinnyMapperとの違いはinsert/update/deleteオプションが使える事です。
```
case class Member(id: Long, name: Option[String], createdAt: DateTime)
object Member extends SkinnyCRUDMapper[Member] {
  ...
}
```
以下のように使います。
```
// create
Member.createWithAttributes('name -> "Alice", 'createdAt -> DateTime.now)
val column = Member.column
Member.createWithNamedValues(column.name -> "Alice", column.createdAt -> DateTime.now)
// update
Member.updateById(123).withAttributes('name -> "Bob")
Member.updateBy(sqls.eq(Member.column.name, "Bob")).withAttributes('name -> "Bob")
// delete
Member.deleteById(123)
Member.deleteBy(sqls.eq(Member.column.name, "Alice"))
```

# [SkinnyCRUDMapperWithId](https://github.com/skinny-framework/skinny-framework/blob/master/orm/src/main/scala/skinny/orm/SkinnyCRUDMapperWithId.scala)

SkinnyMapperはlong型の"id"という名前のカラムをプライマリキーとみなします。（名前はmapperの中でオーバライドできます）

数値でないプライマリキー、または、"case class MemberId(value: Long)" のような型のプライマリキー作成したい場合、
Skinny(CRUD)MapperWithId traits を代わりに使います。そしてこのケースでは、idToRawValue、とrawValueToIdメソッドを実装する必要があります。

object (e.g. MemberId class) のような複雑なオブジェクトをプライマリキーとして使用する必要がある場合、
それも簡単に実装できます。
```
case class MemberId(value: Long)
case class Member2(id: MemberId, name: Option[String], createdAt: DateTime)

object Member2 extends SkinnyCRUDMapperWithId[MemberId, Member2] {
  override lazy val tableName = "member"
  override lazy val defaultAlias = createAlias("m")
  override def idToRawValue(id: MemberId) = id.value
  override def rawValueToId(value: Any) = MemberId(value.toString.toLong)

  override def extract(rs: WrappedResultSet, n: ResultName[Member2]): Member2 = new Member2(
    id        = MemberId(rs.get(n.id)),
    name      = rs.get(n.name),
    createdAt = rs.get(n.createdAt))
}
```
以下のように使います。
```
// create
Member2.createWithAttributes('name -> "Alice", 'createdAt -> DateTime.now)
val m = Member2.column
Member2.createWithNamedValues(m.name -> "Alice", m.createdAt -> DateTime.now)
// update
Member2.updateById(MemberId(123)).withAttributes('name -> "Bob")
Member2.updateBy(sqls.eq(Member.column.name, "Bob")).withAttributes('name -> "Bob")
// delete
Member2.deleteById(MemberId(123))
Member2.deleteBy(sqls.eq(Member.column.name, "Alice"))
```


SkinnyResourceはこのようになるはずです:
```
package controller
import skinny._
import skinny.validator._
import model._

object MembersController extends SkinnyResourceWithId[MemberId] with ApplicationController {
  protectFromForgery()

  implicit override val scalatraParamsIdTypeConverter = new TypeConverter[String, MemberId] {
    def apply(s: String): Option[MemberId] = Option(s).map(model.rawValueToId)
  }

  override def model = Member2
  override def resourcesName = "members"
  override def resourceName = "member"

  // ...
}
```