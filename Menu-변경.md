화면의 메뉴를 재구성하고 변경할때 사용하는 정보들  

1. 메뉴 생성시 불리는 콜백  
  구현해야할 callback 정보들
  ```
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
     override fun onOptionsItemSelected(item: MenuItem?): Boolean{
        item.expandActionView()
     }
  ```

3. 메뉴 종료시  
  ``menuSearch.collapseActionView()``

   