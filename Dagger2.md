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

 Android Support Injecting 모듈을 사용시에는 다음과 같이 변경한다.
```
 @Component(modules = arrayOf(providerModule::class, AndroidSupportInjectionModule::class,..)
 interface DaggerComponent : AndroidInjector<SearchGitHubApp> {
    @Component.Builder
    interface Builder{
     @BindInstance
     fun bindApplication(app: Application) : Builder
     fun build() : DaggerComponent
    }
    //don't need inject
 }

 class SearchGitHub : DaggerApplication() {
   override fun applicationInjector(): AndroidInjector<out DaggerApplication> {
     return DaggerAppComponent.builder().bindApplication(this).build()
   }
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

# 객체를 주입 받는 Class
 객체를 주입받는 클래스또한 Graph에 포함되어야 한다.
 하기 ActivityBinder 추상 클래스가 그 역할을 한다.

  - @Component(modules = arrayOf(...,ActivityBinder::class)
  - ActivityBinder 추상 class 생성
  - @ContributesAndroidInjector :  주입 타겟이 되는 클래스들

    ```
    @Module
    abstract class ActivityBinder {
      @ContributesAndroidInjector (modules = arrayOf(provideModle::class))
      abstract fun bindSignInActivity() : SignInActivity
      ...
    }
    ```
  - 특정 Activity 전용의 주입 모듈의 경우에는 @ContributesAndroidInjector (modules = arrayOf(provideModule::class)) 에 넣고 다음과 같이 class 를 추가한다.
    ```
    @Module
    class provideModule {
      @Provides
      fun provideService() : injectObject
    }
    ```

  - 주입받을 Activity 는 DaggerAppCompatActivity() 를 상속해야한다.
   ```
   class SignInActivity : DaggerAppcompatActivity() {
     @Inject val : injectObject
   }
   ```
