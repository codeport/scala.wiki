## 13.0

### kingori

one way to minimize coupling is to write in a modular style.

* inside of module: implementation
* outside of module: interface

## 13.1 Putting code in packages

### kingori

* scala도 자바와 마찬가지로 package 구조를 가짐. 자바와 동일하게 `package` 키워드 사용함.
* c#과 유사하게 `packaging` 이라는 문법도 제공함.

    package a {
       package b {
           class A
           package test {
               class ATest
           }
       }
    }

## 13.2 Concise access to related code

### kingori

* java는 import만 쓸 수 있는 것과 달리 요상한 방법을 제공함. Listing 13.4 참고.   _근데 이런 방법을 쓰는 게 좋을까?_
  * 이런 방식은 package를 nesting해서 쓸 때만 가능함.
  * java 스타일로 작성한다면 java와 동일. (같은 package일 경우에만 패키지 명 생략 가능)
* 요상한 방법
  * 동일 package의 class는 그냥 접근 가능
  * 자기를 포함하고 있는 package 명은 생략 가능 ex) a.C1 클래스는 a.b.C2 클래스를 b.C2 로 참조 가능함
  * curly brace packaging syntax를 쓸 경우 packaging 외부에서 접근 가능한 대상은 그냥 접근 가능함
* nesting package에서 top level package를 참조할 땐 `_root_` 를 사용함. Listing 13.6 참고. *난 그냥 안쓸래~*

## 13.3 Imports

### kingori

java에서 * 만 _ 로 바꾼 듯 하지만, static import가 따로 구분이 없음

    import a  //single type import
    import a._  // on-demand import . 아~ *가 scala에선 identifier라서 그렇다는군. 아항!
    import a.C1._ //static import

VB의 with와 비슷한 용도의 import도 가능함. List 13.8

    def showFruit(fruit:Fruit) {
      import fruit._
      println(name) // println(fruit.name)
    }

scala의 import는 java의 import보다 유연함
 * 
## 13.4 Implicit imports

## 13.5 Access modifiers

## 13.6 Package objects

## 13.7 Conclusion