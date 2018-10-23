RecyclerView 는 3가지 항목(View, Adapter(ViewHolder), Data)으로 구성되어 있다
  * View : RecyclerView 를 Layout 내에 가지고 있고 화면에 해당 View를 그리고 보여주는 역할을 한다.
  * Adapter : View 의 RecyclerView 의 요구사항을 처리하는 역할을 수행하고 RecylerView 의 생성/연결/삭제등의 콜백함수가 모두 포함되어 있다.
  * ViewHolder : Adapter 를 통해서 서비스되고 RecyclerView 내의 하나의 item 를 그리는 역할을 담당하고 해당 item에 대한 view layout 또한 포함되어야 한다. 
  * Data : 아이템 전체의 정보를 유지하고 있다.

1. View  
  - RecyclerView 를 포함한 메인화면을 구성하는 Activity/Fragment 이다.
  - RecyclerView Resource에 LayoutManager와 adapter를 연동해야 한다.
    ```
        with(rvActivitySearch){
            layoutManager = LinearLayoutManager(this@SearchActivity)
            adapter = this@SearchActivity.searchAdapter
        }
    ```

2. Adapter 객체 구현
  - 한 행을 위한 Layout resource 를 생성해야 한다.
  - ViewHolder 를 선언/상속해서 구현한다.
    ```
      class SearchAdapter : RecyclerView.Adapter<SearchAdapter.ViewHolder>() {
        class ViewHolder(parent : viewGroup) : RecyclerView.ViewHolder(
            LayoutInflater.from(parent.context).inflate(R.layout.item_holder, parent, false)
        )
        // 3개의 함수를 override 해야 한다.
        // viewholder 생성 요청할때 호출됨
        override fun onCreateViewHolder(parent: viewGroup, item : Int) : ViewHolder = ViewHolder(parent)
        // viewholder 에 내용을 채워야 할때 호출된다
        override fun onBindViewHolder(holder : ViewHolder, index : Int) { }
        // data의 count 
        override fun getItemCount(): Int = data.size
      }
    ```   
3. Data 정의  
    여러방법이 있지만 단순하게 Adapter class 에 저장
    ```
      class SearchAdapter...{
        val searchList : MutableList<T> = mutableListOf()
        // 외부에서 searchList 를 갱신이 필요하다면 이를 연동한다.
        fun setItems(list : List<T>) = updateList(list)
      }
     ```
