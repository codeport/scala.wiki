## 12.0

## 12.1 How traits work

### kingori

* trait 선언엔 keyword `trait` 사용.
* class가 trait를 mix-in할 땐 `extends`(superclass가 없는 경우), `with`(superclass를 가진 경우)
   * 여러 trait를 mix-in할 경우엔 with A with B with C ...
```scala
class A {}
class B extends A with T1 with T2 { }   
```
* trait도 type이다.
```scala
scala> trait TTT { }
defined trait TTT

scala> class CCC extends TTT { }
defined class CCC

scala> val a:TTT = new CCC()
a: TTT = CCC@17e5fde
```
* trait의 method를 override할 수 있다
```scala
  trait A { def a() = 3 }
  class B extends A { override def a() = 5 }
```
* java의 interface와달리 field, state를 가질 수 있다.
   * class parameter는 가질 수 없음 : java로 따지면 인자 없는 생성자만 가능함
   * class의 super는 statically bound, trait의 super는 dynamically bound

## 12.2 Thin versus rich interfaces

### kingori

thin interface(method수가 적은 interface) vs. rich interface(method수가 많은 interface)
* rich i/f는 다수의 method를 제공하므로 사용하는 측이 편함
* thin i/f는 구현할 메서드 수가 적어 구현이 편함
==> java는 thin i/f를 선호하는 경향이 있음. (많은 method를 구현하기 힘드니깐) 반면 scala의 trait를 이용하면 rich i/f 사용하기도 용이함.
    * 직접 구현해야 하는 abstract method와(thin i/f)와 함께 이 메서드들을 사용하는 다양한 method를 제공 (rich i/f)

## 12.3 