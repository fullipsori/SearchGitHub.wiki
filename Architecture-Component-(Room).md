RoomDatabse 의 구성요소는 4가지이다.
# Entity
 DB 화일에 저장되는 하나의 테이블에 대응된다.
```
  @Entity(tableName = "mytable")
  class EntityClass(
     @PrimaryKey val id : String,
     @ColumneInfo(name = "saved_name" val savedName : String,
     val index : Int,
     @Ignored val ignoreField : String,
     @Embedded val embeddedClass : OtherClass
  )
  
```
# DAO(Data Access Object) Interface
사용 class 들에서 DB 를 접근하는 operation 으로 구성되며, sql query 문들을 포함한다.
```
@Dao
interface sqlObjectDao {
  @Insert(onConflict = OnConflictStrategy.REPLACE)
  fun add(item : T) 
  @Query("SELECT * FROM mytable")
  fun getTable() : Flowable<List<T>>
  @Query("DELETE FROM mytable")
  fun clearAll()
}
```

# RoomDatabase
Dao 와 Entity 를 연동시켜주는 추상객체이다.
추상함수로서 Dao 객체를 반환하는 함수를 선언해야 한다.
```
@Database(entities=arrayOf(Entitiy::class, version=1)
abstract class roomDatabase : RoomDatabase() {
  abstract fun getSqlObjectDao() : sqlObjectDao
}
```

# database 추상객체를 구현하는 함수
제공되는 api 내에는 Room 의 builder 함수를 통해서 Database 객체를 생성하고
생성된 객체에서 받은 Dao 를 통해서 RoomDB 를 사용하게 된다.
```
// singletone 으로 구성되어야 한다.
private var instance : roomDatabase? = null
fun provideDatabase(context : Context) : roomDatabase
  = instance ?: Room.databaseBuilder(context.applicationContext, roomDatabase::class.java, "myDB").build()
```
