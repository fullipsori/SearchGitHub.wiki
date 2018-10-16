1. Interface Class 선언
  Network Provider 에서 제공할 Interface Class 를 선언한다.

  ` interface AuthApi {
   @FormUrlEncoded @POST("API") @Headers("Accept: application/json")
     fun getAccessToken(...) : Observable<T>
   }
  `

2. 