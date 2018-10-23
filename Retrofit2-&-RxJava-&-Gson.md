필요한 dependencies
```
    implementation "io.reactivex.rxjava2:rxandroid:2.1.0"
    implementation 'io.reactivex.rxjava2:rxjava:2.1.9'

    implementation 'io.reactivex.rxjava2:rxkotlin:2.2.0'

    //square group : retrofit2
    implementation "com.squareup.retrofit2:retrofit:2.4.0"
    implementation "com.squareup.retrofit2:adapter-rxjava2:2.4.0"
    implementation "com.squareup.retrofit2:converter-gson:2.4.0"

    // google gson
    implementation "com.google.code.gson:gson:2.8.5"
```

1. Retrofit2 API Interface Class 선언 .  
  Network Provider 에서 제공할 Interface Class 를 선언한다.  

  ```  
   interface AuthApi {  
     @FormUrlEncoded @POST("API") @Headers("Accept: application/json")  
     fun getAccessToken(...) : Observable<T>  
   }  
  ```   

2. Retrofit2 interface 를 구현하는 함수 제공 
  baseUrl 과 client() 함수를 통해서 OkHttp3 용 instance 를 생성하고 
  Retrofit2 용 변환 Factory(ConverterFactory/CallAdapter) 를 통해서 변환을 진행가능하다.
  ```
  fun provideAuthApi() : AuthApi = 
    Retrofit.Builder().baseUrl("https://github.com")
      .client(OkHttpClient()) // OkHttpClient : Interceptor 추가(LoggingInterceptor)
      // default call apdater 를 RxJava Call adapter 를 통해 받도록 추가한다.
      .addCallAdapterFactory(RxJava2CallAdapterFactory.createAsync()) 
      // object 를 serialize/deserialize 하기 위한 것으로 Gson 타입으로 변환한다.
      .addConverterFactory(GsonConverterFactory.create()) 
      .build()
      .create(AuthApi::class.java)
  ```
3. OkHttp3 용 Interceptor 추가하여 새로운 chain 을 재구성한다.
  
  ```
   .client(OkHttpClient().Builder().run { provideAuthInterceptor(context),...})
         
   private fun provideAuthInterceptor(context : Context) : AuthInterceptor 
       = AuthInterceptor(context.applicationContext)

   internal class AuthInterceptor(context : Context) : Interceptor {
     override fun intercept(chain: Interceptor.Chain) : Response
       = with(chain){
           val newRequest = chain.newRequest().run{
             addHeader(...)
             build()
           }
           proceed(newRequest) //chain 내의 request 를 재생성
       }
   }
   
  ``` 
 
4. 소스 구조  
  Api/Model : 주고받기 위한 data class
  Api : View 에서 호출 가능한 api