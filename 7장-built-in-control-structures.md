* 스칼라의 제어구문  
if, while, for, try, match, function calls.

###7.1 If expressions  
* 일반적인 if문의 기능을 수행한다.  
* if(*expression*) *result1* else *result2* 삼항연산처럼 표현할 수 있다.  
* 위의 방식을 사용하면 코드가 짧아진다.  

    * **val을 사용하면 좋아요!**  
    * 자바의 final변수처럼 사용할 수 있다.  
    * 등식추론에 더 도움이 된다. ["equational reasoning"](http://www.haskell.org/haskellwiki/Equational_reasoning_examples)  
    * 읽기도 쉽고 리팩토링하기도 쉽다.  

###7.2 While loops  
* 일반적인 while문의 기능을 수행한다.  
* do-while문도 있다.  
* 반환형이 Unit이기 때문에 표현식이 아니라 루프라고 한다.  
Unit타입이 반환하는 값는 unit value라고 하며 () 로 표기한다.  
    * **자바와는 다르다.**  
    * 자바의 void와는 다르게 함수의 값을 비교할 수 있다.  
    * 대입식을 비교하는 구문으로 사용하면 루프를 쓰지 말아야 한다.  
    (대입하면 스칼라에서는 결과가 unit value, ()라서 ""이 될 수 없다. > 무한루프로 빠진다. pg.118)  
* while문 대신 함수형으로 재귀호출을 쓸 수 있다.  

###7.3 For expressions  
* 스칼라의 for문은 다양한 방법으로 사용할 수 있다.  
* for(*generator*)  
1. Iteration through collections  
    * 콜렉션의 요소로 반복문을 수행한다.  
    * 콜렉션에 직접 접근한다.  
1. Filtering  
    * for문 안에 if절을 넣어 필터링을 할 수 있다.  
    * for문은 표현식.(타입을 가진 콜렉션이 결과값으로 나오기 때문)  
1. Nested iteration  
    * <- 절을 추가하여 중첩루프로 쓸 수 있다.  
    * {}를 () 대신 쓸 수 있다.(;을 안써도 된다.)  
1. Mid-stream variable bindings  
    * non-trivial이면 변수에 대입하여 사용할 수 있다.(변수는 val)   
1. Producing a new collection  
    * **for** *clauses* **yield** *body* 키워드의 위치에 주의.  
    * [yield에 대한 토론](http://stackoverflow.com/questions/1052476/can-someone-explain-scalas-yield)  

###7.4 Exception handling with try expressions   
* 예외를 던져 메소드를 종료시킬 수 있다.  
1. Throwing exceptions  
    * **throw new** *exception*
    * throw는 반환타입을 가지는 표현식.
    * 타입은 Nothing.  
1. Catching exceptions  
    * catch 절에서는 패턴매칭을 이용하여 exception을 처리한다.  
1. The **finally** clause  
    * 구문이 종료되는 것과 상관없이 항상 수행되어야 하는 코드를 처리한다.  
1. Yielding a value  
    * try-catch-finally도 값을 도출한다.  
    * finally 절에서는 파일닫기와 같은 일(정리정돈?)을 해주는게 좋다.  

###7.5 Match expressions  
* switch문처럼 여러 대안을 선택할 수 있다.  
* _(underscore)는 와일드카드  
* 자바의 switch문과는 다르다.  
    1. 다양한 종류의 타입을 쓸 수 있다.  
    1. break가 없다.  
    1. 값이 도출된다.  

###7.6 Living without break and continue  
* 스칼라에는 break와 continue가 빠져있다.  
* scala.util.control패키지에 있는 Breaks클래스에서 break메소드를 제공한다.  
* Breaks클래스는, breakable메소드에서 처리하는 예외를 던져서 break를 구현한다.  

###7.7 Variable scope  
* 변수를 선언하면 변수는 scope를 가지며 일반적으로 {}로 표기된다.  
* 같은 scope에서는 동일한 이름의 변수를 쓸 수 없다.(scope이 다르면 쓸 수 있다는 말~)  
* 변수는 새 이름으로 의미있게!  

###7.8 Refactoring imperative-style code  
* imperative 코드를 functional하게 바꿔보자.  

![옥토버](http://octodex.github.com/images/oktobercat.png)