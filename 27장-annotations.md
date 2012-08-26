##27.1 Why have annotations?

* 프로그램을 컴파일해서 실행하는 것 외에도 많은 작업들이 있다.

    1. Scaladoc처럼 문서 자동생성
    1. 선호하는 스타일로 코드 이쁘게 출력
    1. 일반적인 오류 검증
    1. 타입 검증

* 이러한 작업을 메타프로그래밍 도구라고 부른다.
* 스칼라의 철학은 코어언어에서 최소한의 지원만 해서 다양한 메타프로그래밍 도구를 작성할 수 있게 하는 것이다. 

##27.2 Syntax of annotations

```
@deprecated def bigMistake() =
```
```
(e: @unchecked) match {
}
```

* 내부적으로 스칼라는 어노테이션 클래스의 생성자를 호출하는 것처럼 표현한다. `@`를 `new`롤 대체한다. 대신 어노테이션을 어노테이션의 인자로 쓸 수는 없다.

#27.3 Standard annotations

* `@depreacated`, `@deprecated("use NewShinyMethod() instead")`
* `@volatile` : 동시성프로그램에서 뮤터블상태를 사용하는 경우
* `@serializable` : 직렬화할 클래스
* `@SerialVersionUID(1234)`  : 클래스 현재버전의 시리얼번호
* 자동 `getter`, `setter`를 위해서 `@scala.reflect.BeanProperty` 제공
* `@tailrec` : 꼬리재귀 최적화함
* `@unchecked` : 패턴매칭에서 예외경우를 검사하지 않음
* `@native` : 스칼라코드대신에 런타임에서 메서드의 구현체를 제곰함