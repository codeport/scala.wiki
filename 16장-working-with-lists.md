## 16.1 List literals
### daclouds

List는 array와 유사하지만 중요한 **두 가지 다른 점**이 있다.

* List
  * immutable, recursive structure
* Array
  * mutable, flat

## 16.2 The List type
### daclouds

* Like arrays, lists are _homogeneous_: list의 요소는 모두 같은 타입이다.
* scala에서 list type은 _covariant_ 이다.
  * S가 T의 subtype이라면, List[S]는 List[T]의 subtype이다.

    > 예를들면, List[String]은 List[Object]의 subtype이다.  

* empty list의 타입은 List[Nothing]임을 기억하자. 
  * Nothing은 Scala's class hierachy의 bottom type이다. (Scala의 다른 모든 타입의 subtype이다.)  
  * 왜냐하면 list는 covariant이기 때문에 List[Nothing]은 List[T]의 subtype이고,  
    empty list object는 List[T]에 들어갈 수 있는 모든 list 타입의 객체라고 볼 수 있다.  
    그렇기 때문에 다음과 같은 코드도 허용된다.

```scala
    // List() is also of type List[String]!
    val xs: List[String] = List()
```
## 16.3 Constructing lists  
###zeide  
+ 모든 list는 Nil과 ::(cons)로 생성된다.  
* Nil은 empty list를 말한다.  
* ::(cons)는 list의 확장을 말한다.  
```    
    scala>  val fruitList = "apple" :: "orange" :: "grape" :: "banana" :: Nil
    fruitList: List[java.lang.String] = List(apple, orange, grape, banana)

    scala> "watermelon" :: fruitList
    res12: List[java.lang.String] = List(watermelon, apple, orange, grape, banana)
```

## 16.4 Basic operations on lists  
###zeide  
+ list의 기본 동작은 다음 세가지로 볼 수 있다.  
    - head : list의 첫번째 엘리먼트 반환  
    - tail : 첫번째 엘리먼트를 제외한 요소의 리스트를 반환  
    - isEmpty : list가 비어있으면 true를 반환  
* List 클래스에 메소드로 정의되어 있다.  

## 16.5 List patterns  
## 16.6 First-order methods on class List  
## 16.7 Higher-order methods on class List  
## 16.8 Methods of the List object  
## 16.9 Processing multiple lists together  
## 16.10 Understanding Scala’s type inference algorithm  