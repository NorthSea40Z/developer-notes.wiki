https://stackoverflow.com/questions/69834782/how-to-implement-koin-dependency-injection-in-room-mvvm-architecture

```
single {
   Room.databaseBuilder(
     androidApplication,
     RunningDatabase::class.java,
     RUNNING_DATABASE_NAME
 ).build()
}
```
```
single<RunningDao> {
  val database = get<RunningDatabase>()
  database.getRunDao()
}
```