Rxbinding 을 사용하면 ui 에서 발생하는 event를 observing 할수 있게 된다.  
1. rxbinding2 for kotlin 을 사용하기 위해서는 다음의 라이브러리를 추가한다.  
`implementation 'com.jakewharton.rxbinding2:rxbinding-appcompat-v7-kotlin:2.2.0'`  
2. CompositeDisposable 을 추가해서 observing 하지 않을시에 자원을 반환할 수 있도록 한다.
3. event observing
  ```
  searchView = (menuSearch.actionView as SearchView)
  disposables += searchView.queryTextChangeEvents()
        .filter{ it.isSummitted }
        .map{ it.queryText().toString() }
        .filter{ it.isNotEmpty }
        .observeOn(AndroidSchedulers.mainThread())
        .subscribe({ next -> }, { throwable -> })
   ```