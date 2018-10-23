# Lifecycle Components
Activity/Fragment 의 lifecycle 에 맞게 어떤 작업을 수행해야 할때 기존에는 그에 맞는 콜백함수를 구현하지만,
지금은 다른 Observer 클래스에서 해당 이벤트를 받아서 동작을 수행할 수 있슴.

필요한 dependencies  
   ```
   implementation 'android.arch.lifecycle:extensions:1.1.1'  
   kapt 'android.arch.lifecycle:compiler:1.1.1'
```

  1. LifecycleOwner, LifecycleObserver
    - Activity/Fragment 는 기본적으로 LifecycleOwner 로서 구현되어 있슴 
    - lifecycle 에 따라서 처리해야할 잡은 LifecycleObserver 인터페이스를 구현
   ```
    class AutoClearedDisposable(private val lifecycleOwner : AppCompatActivity, ...) : LifecycleObserver {
    }
  ```
  2. Event/State 에 따라서 동작하는 코드를 Observer에 구현한다.
  ```
    class AutoClearedDisposable(private val lifecycleOwner : AppCompatActivity, ..., private val compositeDisposables : CompositeDisposables) : LifecycleObserver {
      fun add(disposable : Disposable) {
        check(lifecycleOwner.lifecycle.currentState.isAtLeast(Lifecycle.State.INITIALIZED))
        compositeDisposables += disposable
        ...
      }
      @OnLifecycleEvent(Lifecycle.Event.ON_STOP)
      fun actionOnStop(){
        compositeDisposables.clear()
      }
    }    
  ```

  3. LifecycleOwner 가 LifecycleObserver 를 추가함으로서 Event가 전달될 수 있도록 한다.
  
  ```
    class SignInActivity : AppCompatActivity() {
      private val lifecycleObserver : AutoClearedDisposable(this)
      override fun onCreate(...){
        lifecycle += lifecycleObserver
      }
    }
  ```