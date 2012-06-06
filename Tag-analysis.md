# 사용자 tag 분석

>  제공된 사용자의 북마크 정보 중 tag를 분석하여 유의미한 정보를 
> 추출하는 내용으로 실습을 진행할 예정

## 준비할 내용

> 다음의 내용을 참고하여 JSON 문자열을 패턴 매칭하여 분석할 수 있도록 실습/준비한다.

### 환경 준비

1. Scala Project Template 기반의 환경
    - [github의 scala project template][scala-project-template]을 참고
    - 저번 주에 내용이 살짝 업데이트 됨
        - scala 2.9.2 기준으로 버전업
        - JUnit 4.9를 사용
        - sbt 의존성 관리시 %%를 이용한 버전명 자동추가 활용
            - 기존 방식: `libraryDependencies += "org.scalaz" % "scalaz-core_2.9.2" % "6.0.4"`
            - %% 활용: `libraryDependencies += "org.scalaz" %% "scalaz-core" % "6.0.4"`
    - 이전에 설정된 프로젝트를 사용해도 무관
    - README.md에 새로 추가된 [프로젝트 템플릿 가져오기][spt-usage]는 한 번 참고삼아 읽어볼 것. 프로젝트 템플릿에 대한 원격지/브랜치를 별도로 분리해 템플릿이 업데이트 되면 이를 반영할 수 있도록 안내함.


### 패턴매칭을 이용한 JSON 문자열 내 태그 정보 분석

1. JSON 정보 parse (패턴매칭 활용)
    - bookmark는 다음과 유사한 형태로 제공된다.

            {
                "userid": "nephilim",
                "bookmark-href": "http://stackoverflow.com/questions/927911/how-can-i-hit-my-friend-outsider-legally",
                "tags": ["stackoverflow","json","lift", "scala"]
            }
    - 패턴 매칭을 활용하여 JSON 문자열에서 정보를 추출한다.

            match jsonBookmark {
                case Bookmark(userid,href,tags) => {
                    // trie에 tag를 key 
                }
            }

## 자료구조

* pis 24장의 다음 자료구조를 미리 실습해오면 더할 나위 없이 좋다
    1. Hash Trie
    2. [Red-Black Trees](http://ko.wikipedia.org/wiki/%EB%A0%88%EB%93%9C-%EB%B8%94%EB%9E%99_%ED%8A%B8%EB%A6%AC)
    3. [Bit Set](http://stackoverflow.com/questions/3140806/bitset-memory-usage-in-scala)
    4. Array Sequence
    5. Array Stack


[scala-project-template]: https://github.com/nephilim/Scala-Project-Template
[spt-usage]:https://github.com/nephilim/Scala-Project-Template#%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%ED%85%9C%ED%94%8C%EB%A6%BF-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0
