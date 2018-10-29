화면의 상단 기본 메뉴를 재구성하고 변경할때 사용하는 정보들  

1. 메뉴 생성시 불리는 콜백  
  구현해야할 callback 정보들
  ```
    // Menu 가 최초 생성될시에 불리는 콜백함수로서 자신이 만든 menu 를 inflate 시키는 작업이 필요하다.
    onCreateOptionsMenu(menu: Menu): Boolean {
      menuInflater.inflate(menu_res, menu)
      menuSearch = menu.findItem(R.id.app_bar_search)
      searchView = (menuSearch.actionView as SearchView).apply{
        setOnQueryTextListener(object : SearchView.onQueryTextListener {
           override fun onQueryTextSubmit(){}
           override fun onQueryTextChange(){}
        }
      }
    }
   ```  

2. 아이템 선택시 불리는 콜백
  ```
    // 메뉴가 선택이 될시에 불리는 콜백함수로서 expandActionView() 를 통해서 활성화 해야한다.
     override fun onOptionsItemSelected(item: MenuItem?): Boolean{
        item.expandActionView()
     }
  ```

3. 메뉴 종료시  
  ``menuSearch.collapseActionView()``

   