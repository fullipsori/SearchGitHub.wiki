* 목적 : ViewModel 의 목적은 Activity/Fragment 의 Start/Stop 에도 값을 유지함으로서 이를 통해 View 가 업데이트 될 수 있도록 하기 위함이다. onSavedInstance(bundle : Bundle) 을 통해서도 할 수 있지만 bundle 타입은 제한적인 타입으로서 이를 확대한 개념으로 보면 된다.

* 구성
  - ViewModel 을 상속한 Class
   ``` 
     class SignInViewModel(val auth : AuthApi, val authTokenProvider : AuthTokenProvider) : ViewModel() {
     }
   ```  
  - ViewModelProvider.Factory 를 사용한 Factory class
   ViewModel 초기화 파라미터를 넘겨주기 위해서는 Factory 를 통해서 진행한다.
   ```
    class SignInViewModelFactory(val auth : AuthApi, val authTokenProvider : AuthTokenProider) 
        ViewModelProvider.Factory(){
      override fun <T : ViewModel?> create(modelClass: Class<T>): T {
        return SignInViewModel(authApi, authTokenProvider) as T
      }
    }
   ```
   - Activity 에서 ViewModel 초기화
   ```
   private val viewModelFactory by lazy { SignInViewodelFactory(provideAuthApi(), AuthTokenProvider()) }
   private val viewModel  by lazy { ViewModelProviders.of(this, viewModelFactory).get(SignInViewModel::class.java) }
   ```

* viewModel 사용시 고려해야할 사항들
  - observer pattern 들을 이용해서 view 와 viewModel 간에 rx 형식으로 연결시켜주는게 좋다.
   ``` 
     class SignInViewModel(val auth : AuthApi, val authTokenProvider : AuthTokenProvider) : ViewModel() {
       // subscribe 시점 이전의 가장 최신 메세지부터 받기를 원할시
       val behaviorSubject : BehaviorSubject<T> = BehaviorSubject.create()
       // subscribe 시점 부터의 메세지를 받길 원할시 
       val publishSubject : publishSubject<T> = PublishSubject.create() 
       
       fun loadAuth() = authApi.getAccessToken(...)
              .doOnSubscribe { stateSubject.onNext(it) }
              .subscribe (behaviorSubject.onNext(it)) { publishSubject.onNext(err->message)}
     }

     //viewDisposables 은 Activity 의 완전종료까지는 유지되어야 함으로 다른 lifecycle event(ON_DESTROY) 로 관리될 필요가 있다.
     class SignInActivity():AppCompatActivity() {
       override fun onCreate() {
         viewDisposables += viewModel.behaviorSubject.subscribe{...}
         viewDisposables += viewModel.publishSubject.subscribe{...}
       }
     }
   ```       
   