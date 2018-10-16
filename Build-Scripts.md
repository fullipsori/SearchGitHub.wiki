# 프로그램 환경 구성
 ##  build.gradle
   * 프로그램 전체에서 사용하는 라이브러리와 SDK 버전등을 관리
   * `apply from: file ('dependencies.grale)` : dependency 화일을 포함할 수 있다.
   * `classpath "com.android.tools.build:gradle:$androidPluginVersion` : "$androidPluginVersion" 은 dependency 화일에 포함된 변수이다.
