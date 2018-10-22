Dagger 는 서로 다른 객체를 통해 서로간의 의존성에 따라서 객체를 주입할 수 있도록 한다.

# Component Interface
객체 Graph 를 생성하고 이를 주입받기 위한 대상을 선언하는 인터페이스이다.
```
@Component(modules = arrayOf(providerModule::class))
interface DaggerComponent {
  // Application/Activity 등의 객체를 Graph 에 추가하는 경우 Builder 클래스를 제공해야 한다.
  @Component.Builder
  interface Builder {
    @BindsInstance
    fun bindApplication(app: Application) : Builder
    //build 함수를 제공해서 DaggerComponent 를 생성할 수 있도록 한다.
    fun build() : DaggerComponent
  }
  
  //DaggerComponent 를 주입한다.
  fun inject(app : Application)
}
```

# Module
객체를 제공하는 모듈이다
```
@Module
class provideModule {
  @Provides
  fun provideBurger(bun : Bun, patty: Patty) : Burger {
    return Burger(bun, patty)
  }
}
```

# 객체를 제공받는 객체
```
class serviceModule {
  @Inject
  fun funtion(burger : Burger) = burger.xxx
}
```