### drypot님의 한글 번역

* [Parameterize Arrays With Types](http://drypot.com/post/190)
* [List](http://drypot.com/post/191)
* [Tuple](http://drypot.com/post/192)
* [Set, Map](http://drypot.com/post/193)
* [Functional Style](http://drypot.com/post/194)
* [File Reading](http://drypot.com/post/195)

### Step 7. Parameterize arrays with types

* new를 사용해서 오브젝트나 클래스 인스턴스를 생성한다.
* `0 to 1`은 `(0).to(2)`이다. 이 문법은 명시적인 리시버가 있을때만 가능하다.
* 하나 이상의 값을 감싸는 괄호를 변수에 적용했을때 해당 변수의 apply 메서드를 호출한다.  
ex)greetStrings(i)가 greetStrings.apply(i)가 된다.  
이와 유사하게 값을 할당할 때, greetStrings(0) = "hello" 는 greetStrings.update(0, "hello") 가 된다.

### Step 8. Use lists

* 평셔널 프로그래밍의 주요 아이디어중 하나는 사이드이펙트를 갖지 않는 것이다.
    - 메서드는 계산후 값을 리턴해야 한다.
    - 덜 복잡해지고 재사용할 수 있다.
    - 타입 오류를 체크할 수 있다.
    - 객체는 불변하게 만든다.
* Scala의 List는 항상 불변(immutable)하다.
* `:::`는 리스트를 이어붙힌다.
* `::`는 cons라고 읽으며 리스트의 앞에 새로운 엘리먼트를 추가한 새로운 리스트를 리턴한다.
    - cons로 리스트를 생성하면 마지막에 Nil을 추가한다.(이유는 아래를 참고)
* 콜론으로 끝나는 메서드는 right operand이다.
    - `1::two`는 `two.::(1)`이다.

### Step 9. Use tuples

* tuple은 유용한 컨테이너 객체이다.
    - 튜플은 불편하다.
    - 다른 종류의 타입을 함께 담을 수 있다.
    - 현재 스칼라는 Tuple22까지 지원한다.
    - 튜플의 엘리먼트에 접근할 때는 tuple._1과 같이 접근한다.(타입이 다르기 때문에 별수 없음)
    - 튜플의 인덱스는 1부터 시작한다.

### Step 10. Use sets and maps

* mutable set은 += 메서드가 있고 immutable set은 없다.
* mutable set은 재할당될 필요가 없으므로 변수가 val이 될 수 있고 immutable set은 재할당이 되어야 하므로(+=를 사용해서) 반드시 변수가 var가 되어야 한다.
    - immutable : obj = obj + "string"
    - mutable : obj.+=("string")
* Map은 기본적으로 immutable이다.(no import)

### Step 11. Learn to recognize the functional style

* 펑셔널 프로그래밍을 배우면 더 나은 프로그래머가 될 수 있다.
* var가 있으면 imperative style이고 val만 있으면 functional style이라고 할 수 있다.
* 평셔널 코드가 더 깔끔하고 간결하다.
* 리턴타입이 Unit이면 사이드이펙트가 있다는 의미이다.
* 사이드 이펙트를 최소화 하면 테스트가 쉬운 이점도 있다.
* 스칼라 프로그래머의 자세
    - val, immutable 객체, 사이드이펙트 없는 메서드 선호
    - 그 다음 필요할 때 var, mutable 객체, 사이드이펙트있는 메서드 사용

### 질문

* p87의 Why not append to lists?는 리스트라서 뒤에 붙히는게 느리다는 건가요?
* Set등의 경우 mutable과 immutable이 이름이 동일한데 혼동될 여지는 없나요?
* 추론되는 타입에 대해서도 import를 해야하나요?
* Listing 3.10의 컨벤션은 좀 혼란스럽지 않은가요?

----

### anarch

#### Parameterize Arrays With Types

```scala
    val greetStrings = new Array[String](3)
    greetStrings(0) = "Hello"
    greetStrings(1) = ", "
    greetStrings(2) = "world!\n"
    for (i <- 0 to 2)
        print(greetStrings(i))
```

- 객체를 생성할때
    - new 을 사용한다.
    - 값이나 타입을 인자로 초기화할 수 있다.
- Array의 각 원소는 ( ) 를 통해 접근한다.
- 모든 오퍼레이션의 호출을 메소드 호출이다. 
    - 1 + 2 
    - (1).+(2)
- ()은 apply()와 같다. 
    - greetStrings(0) == greetStrings.apply(0)
- () 할당은 update()와 같다.
    - greetStrings(0) = 1
    - greetStrings.update(0,1)
- Array 생성

```scala
val array = Array(1,2,3)
val array = Array.apply(1,2,3)
```

-  Array은 Sigleton object일까?


#### Use lists

- functional style의 가장 큰 개념중 하나는 method이 side-effect가 없다는 점.
- Array와 List는 element의 Type이 같어야 하지만, Array은 mutable하고, List은 immutable이다. 
- List는 functional programming이 가능하도록 만들어져 있다. 


#### Use sets and maps

#### Learn to recognize the functional style

#### Read lines from a file


