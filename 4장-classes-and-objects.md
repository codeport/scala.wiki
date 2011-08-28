### drypot님의 한글 번역

* [Class](http://drypot.com/post/196)
* [Semicolon Inference](http://drypot.com/post/197)
* [Singleton](http://drypot.com/post/198)
* [Application](http://drypot.com/post/199)

### Class, fields, and methods

* private로 멤버변수를 선언하려면 앞에 private라고 쓴다
* 기본 접근레벨은 public이다
* 메서드 파라미터는 val이다
* return문이 없으면 마지막 값이 리턴된다(return문을 안쓰는걸 권한다)
* 메서드가 하나의 표현식만 있으면 중괄호를 없앨수 있고 def부터 한줄로 쓸 수 있다
* 사이드 이펙트가 있는 메서드는 리턴타입과 =를 제거하고 바디를 중괄호로 감싸서 표현할 수 있다

### Semicolon inference

* 세미콜론은 옵셔널이다
* 여러줄에 문장을 쓰려면 괄호로 묶거나 오퍼레이터를 문장의 마지막에 쓴다

### Singleton objects

* 싱글톤오브젝트가 클래스와 같은 이름일 때 이것을 클래스의 companion object라고 부르고 두 클래스는 같은 소스파일에 있어야 한다
* companion object의 클래스는 companion class라고 부른고 두 클래스는 서로 private에 접근할 수 있다
* 싱글톤오브젝트는 static 메서드들읠 담고 있을 뿐만 아니라 first-class 오브젝트이다
* 클래스와 싱글톤오브젝트의 차이점은 싱글톤오브젝트는 파라미터를 받을수 없다(new로 생성할수 없다.)
* companion class와 같은 이름이 아닌 싱글톤 오브젝트를 standalone object라고 부른다

### A Scala application

* 스칼라는 Predef 싱글톰 오브젝트의 멤버로 `java.lang`와 `scala`를 import한다
* 스칼라에서는 파일명을 맘대로 할 수 있지만 찾기 쉽도록 클래스와 같은 파일명을 권한다
* 스크립트는 결과 표현식으로 끝나야 한다
* scalac로 파일을 컴파일 할 수 있다
* fsc(fast Scala compiler)를 쓰면 서버데몬이 실행되고 컴파일할 파일리스트를 데몬에 보내서 즉시 컴파일 할 수 있다.

### The Application trait

* 스칼라는 scala.Application 트레이트를 제공한다(extends Application)
* extends Application하면 main메서드를 작성할 필요 없이 줄괄호안에 바디를 적으면 자동으로 메인메서드가 된다
* 대신 단점이 있다
    - 커맨드라인의 아규먼트를 넘길 수 없다
    - JVM 쓰레드모델의 제한때문에 멀티쓰레드 프로그램이면 명시적인 main을 사용해야 한다
    - 몇몇 JVM에서는 옵티마이징을 하지 않는다

### 질문

* p113의 주석에 java의 static import와 유사하다는게 무슨 말인가요?

----

### anarch

#### 4.1 Classes,fields and methods

- val,var,def
    - val와 var의 차이 
        - val,var이 없다면, 기본으로 val이다. 
        - reassign 여부.
    - reassign하지 못하는 것과 Immutable,mutable의 관계. 
    - val,var 과 def의 차이 
        - 호출시에 eval의 여부. (함수는 매번 평가당한다.) 
- lazy var
- Unit과 return 
    <pre><code>
        def f() : Unit = "this string gets lost"
        def f() : String = "this string gets returned"
    </code></pre>

#### 4.2 Semicolon inference

- 기본적으로 Semicolon 없이 가능하다. 
- 두 문장을 한 라인에서 작성하려고 할때 필요하다. 
- 두 문장으로 인식.
<pre><code>x
+y
</code></pre>
- 한 문장으로 인식. 
<pre><code>
(x 
+ y)
</code></pre>
- 세 문장으로 인식. 
<pre><code>
x+
y+
x
</code></pre>

#### 4.3 Singleton objects

- Scala는 Java와 다르게 Class에 static members가 없다. 
- 대신, Scala는 Singleton object이 있다. 
- 만일 Class와 Object이 이름을 공유하면(같은 이름이면), 이 Singleton object은 Companion object.이다. 
    - Class와 Object은 서로 private members을 접근 할수 있다. 
        - [NeedExample]
- Singleton object은 first-class object이다. 
- Singleton object을 정의하는 것이 Type을 정의하는 것은 아니다. 
    - Singleton object의 type은 Companion class의 type이다. 
    - class나 trait을 확장해서 Singleton object을 정의 할수 있다. 
    - Singleton object을 확장 할수 는 없다. 

#### 4.4 A Scala Application

- Scala program을 실행하려면,
    - Standalone singleton object에 Result type이 Unit이고, Array[String] 파라미터만 가진 main 메소드가 있으면 된다. 

#### 4.5 The Application trait

- scala.Application이는 몇가지 공통적인 요소을 가지고 있는 trait이다. 
    - main method을 만들 필요 없다. 
- primry constructor 
    - class/object의 body부분. 
    - class/object이 생성될때 실행된다.
- command-line argument을 사용하면,이trait을 사용 할 수 없다.
- JVM threading model 때문에 multi threading program에서는 main method을 사용해야 한다. 
- JVM의 특정 구현은 Application trait으로 실행되는 object의 생성 코드에 대한 최적화가 되어 있지 않다.
- 간단하게 single-therad일때만 쓰라. 

---

### kingori

- Application 이 trait라는 걸 이제서야 알았음. 맨날 extends만 하다보니.
 - main() 의 내용이 생성자 안에서 호출이 되는 거군. (그럴 줄 알았음)
- Application과 main() 은 서로 장/단점이 있음.
 - Application은 타자가 편하긴 하지만 간단한 앱에서만 유용.
 - command args, 멀티쓰레드, 최적화가 필요할 땐 main() 
- scalac 가 느린 건 컴파일러를 띄우기 위한 초기화 작업이 필요해서임 -> fsc를 이용하자. 
 - intelliJ에선 어떻게 해야 할까?
- *질문*: 68pg 에서 언급한 synthetic class가 뭘까? $가 붙는 다는게 무슨 의미? java에서 inner class등에 $ 붙는 건 알지만.
- companion class가 없는 singleton obj. 를 standlone object라고 부름.
- *질문*: 67pg. 마지막 줄의 내용이 뭐지? type A에선 extends하지 않고 object A가 맘대로 triat를 mixin하거나, 다른 클래스를 extends할 수 있단 소린가?
- procedure style: function을 정의할 때 = 없이 { } 로만 감싸는 형태.
- procedure: a method that is executed only for its side effects.

