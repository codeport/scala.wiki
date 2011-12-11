## 17.1 Sequences  
시퀀스 타입은 정렬된 데이터를 보여준다.  

+ Lists  
    - 리스트의 시작에서 아이템을 추가/삭제가 빠르다.  
    - 임의의 인덱스에 있는 아이템을 접근은 빠르지 않다.(인덱스에 접근하기 위해 iterate)  
    - 알고리즘에 유용하다.  
* [Arrays](http://www.scala-lang.org/docu/files/collections-api/collections_38.html)  
    - 임의의 엘리먼트 접근 및 0기반의 인덱스로 엘리먼트를 얻거나 업데이트 하는 것이 용이하다.  
    - 스칼라의 배열은 Array(1,2,3), 자바의 배열은 Array[1,2,3]  
* List buffers  
    - List에 엘리먼트를 추가하면 마지막에 reverse를 호출하게 된다. >> 이걸 피하는 방법으로 사용  
    - ListBuffer는 mutable object이며  
    - += append +=: prepend, 엘리먼트를 추가하고 toList를 호출하면 List가 생성된다.  
    - 스택오버플로우의 가능성을 제거한다.  
* Array buffers  
    - 시퀀스의 시작과 끝에 엘리먼트를 추가/삭제를 빼고 Array와 비슷하다.  
    - ArrayBuffer를 사용하기 위해서는 scala.collection.mutable.ArrayBuffer를 import한다.  
* [Strings](http://www.scala-lang.org/docu/files/collections-api/collections_39.html) (via StringOps)  
    - String은 StringOps로 implicit conversion되어 StringOps의 메소드를 사용할 수 있다.  

## 17.2 Sets and maps  
스칼라 collection에서는 immutable과 mutable한 Set/Map을 제공한다.  
기본적으로 사용하는 Set/Map은 immutable이며 mutable을 사용하려면 명시적으로 import해야 한다.  
immutable사용을 장려하는 차원으로, Predef에서 immutable을 쉽게 접근할 수 있도록 암시적으로 import했다.
```    
    object Predef {  
     type Map[A, +B] = collection.immutable.Map[A, B]  
     type Set[A] = collection.immutable.Set[A]  
     val Map = collection.immutable.Map  
     val Set = collection.immutable.Set  
     // ...  
    }
```

한 소스파일에서 immutable과 mutable을 같이 쓰고 싶으면 패키지 이름으로 import한다.  
`scala> import scala.collection.mutable`  

+ Using sets  
    - Set은 키의 성질을 갖고 있어 동일한(==) 객체는 한 번밖에 저장되지 않는다.  
* Using maps  
    - index가 0으로 시작하지 않는 것만 빼면 Array와 비슷하다.  
    - Map을 생성할 때는 key와 value의 타입을 지정해야 한다.  
* Default sets and maps  
* Sorted sets and maps  