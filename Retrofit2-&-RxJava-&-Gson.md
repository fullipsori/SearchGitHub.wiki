1. Interface Class 선언 .  
  Network Provider 에서 제공할 Interface Class 를 선언한다.  

  ```  
   interface AuthApi {  
     @FormUrlEncoded @POST("API") @Headers("Accept: application/json")  
     fun getAccessToken(...) : Observable<T>  
   }  
  ```   

2. provider 함수 제공   
  Retrofit2 객체를 생성하고 interceptor 들을 연동한 AuthApi 객체를 제공한다.
  ```
  fun provideAuthApi() : AuthApi = 
    Retrofit.Builder().baseUrl("https://github.com")
      .client(OkHttpClient()) // OkHttpClient : Interceptor 추가(LoggingInterceptor)
      .addCallAdapterFactory(RxJava2CallAdapterFactory.createAsync()) // default call apdater 를 RxJava Call adapter 를 통해 받도록 추가한다.
      .addConverterFactory(GsonConverterFactory.create()) // object 를 serialize/deserialize 하기 위한 것으로 Gson 타입으로 변환한다.
      .build()
      .create(AuthApi::class.java)
  ```

3. 소스 구조   
  Api/Model : 주고받기 위한 data class
  Api : View 에서 호출 가능한 api