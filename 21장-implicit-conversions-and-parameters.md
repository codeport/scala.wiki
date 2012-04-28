## 21.1 Implicit conversions    

+ implicit conversion을 사용하지 않으면 Java의 inner class를 사용하는 것과 비슷하다.    

```
ActionListener actionListener = new ActionListener() {
        @Override
        public void actionPerformed(ActionEvent e) {
            // TODO Auto-generated method stub
            System.out.println("pressed!");
        }
    };//Java
```

```
import javax.swing._
import java.awt.event._
val button = new JButton
button.addActionListener(
    new ActionListener {
      def actionPerformed(event: ActionEvent) {
        println("pressed!")
      }//Scala
} )
```

스칼라스러운 표현으로 바꿔보아요.

## 21.2 Rules for implicits

+ implicit 키워드를 사용하면 컴파일러가 implicit로 알아챕니다.
    - 변수, 함수, 객체정의 등 사용가능
* single identifier 로 범위에 있거나 소스나 타깃의 타입과 관계가 있어야 합니다.
* 컴파일러는 implicit를 한 번 읽습니다.
* 명시적으로 된 코드를 우선합니다.
* implicit conversion 의 명칭이 문제가 되는 때
    - 프로그램의 어느 위치에서라도 implicit conversion 을 가능케 하고 싶을 때
* implicit가 시도되는 지점
    - conversions to an expected type
    - conversions of the receiver of a selection
    - implicit parameters

## 21.3 Implicit conversion to an expected type

+ 타입을 변환시킬 때 사용한다.
* complier가 implicit conversion을 찾아보고 없으면 타입매치에러를 낸다.
* smaller 에서 larger 변환은 [Predef](http://www.scala-lang.org/api/current/index.html#scala.Predef$)에서 제공한다.

    > A number of commonly applied implicit conversions are also defined here, 
and in the parent type LowPriorityImplicits. 
Implicit conversions are provided for the "widening" of numeric values, 
for instance, converting a Short value to a Long value as required, 
and to add additional higher-order functions to Array values.

## 21.4 Converting the receiver

+ 두가지 유형이 있다.
    - 새 클래스를 기존 클래스 계층에 사르르...
    - DSLs 사용을 제공

## 21.5 Implicit parameters

+ argument리스트에 위치
* 파라미터 각각에 적용되는게 아니라 리스트 전체에 적용
* 흔한 타입말고 레어한 타입을 implicit로 설정

## 21.6 View bounds

+ 파라미터의 이름문제로부터 해방, 메소드 헤더를 짧게 만들어준다.
* view bound(<%) 를 사용하면 upper bound(<:) 더 많은 타입을 사용할 수 있다.

## 21.7 When multiple conversions apply


## 21.8 Debugging implicits

+ scalac -Xprint:typer 사용하여 타입을 체크할 수 있다.