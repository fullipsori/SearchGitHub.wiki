# ConstraintLayout 의 동작 방식

ConstraintLayout 은 LinearLayout 등을 모두 대체 가능하다.
 - 성능이 뛰어나서 애니메이션 작업에 유리하다. 
 - 축에 해당하는 constraints 를 설정해야 한다. 즉 내자신이 다른 view 와 어떤 기준을 가지고 위치가 결정이 되는가이다.
 - wrap_content/match_constraints/fixed 
   * wrap_content : content 를 감싸는 크기
   * match_constraints : 설정된 constraints 를 기준으로 max 크기로 설정됨
   * fixed : 항상 고정된 크기

```
    <Button
        android:id="@+id/button"
        android:layout_width="wrap_content"  : width 는 content 를 감싸는 최소크기이다.
        android:layout_height="wrap_content" : height 는 content 를 감싸는 최소크기이다.
        android:layout_marginStart="40dp"    : 왼쪽 여분을 절대값으로 지정한다.
        android:layout_marginTop="108dp"     : 위쪽 마진을 절대값으로 지정한다.
        android:text="Button"
        app:layout_constraintStart_toStartOf="parent"  : 왼쪽 시작점의 기준축은 parent 이다.
        app:layout_constraintTop_toTopOf="parent" />   : 위쪽 시작점의 기준축은 parent 이다.

    <Button
        android:id="@+id/btnActivitySignInStart"
        android:layout_width="wrap_content" 
        android:layout_height="wrap_content"
        android:layout_marginStart="8dp"
        android:layout_marginTop="8dp"
        android:layout_marginEnd="8dp"
        android:layout_marginBottom="8dp"
        android:text="START WITH GITHUB"
        app:layout_constraintBottom_toBottomOf="parent" : Bottom 은 parent의 bottom 을 축으로 결정된다.
        app:layout_constraintEnd_toEndOf="parent"   : End는 parent 의 end 을 축으로 결정된다. 
        app:layout_constraintStart_toStartOf="@+id/button"  : Start 는 id/button 의 시작점을 축으로 하여 결정된다.
        app:layout_constraintTop_toBottomOf="@+id/button" /> : Top 은 id/button 의 Bottom 을 축으로 하여 결정된다.

```

# 애니메이션을 그리는 방법
 