# Chapter 16
# Working with Lists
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
