# SBT 시작하기 

## SBT란? 

 * SBT는 자바의 ant,maven처럼 빌드 도구입니다. ant나 maven이 xml으로 빌드 설정파일을 구성하는것에 반해 SBT는 스칼라 코드로 프로젝트나 플러그인 설정을 합니다. 
 * [http://code.google.com/p/simple-build-tool/](http://code.google.com/p/simple-build-tool/)

## 설치하기 

* [sbt-launch-0.7.4.jar](http://simple-build-tool.googlecode.com/files/sbt-launch-0.7.4.jar) 을 다운받아서 다음과 같은 쉘 실행파일을 만듭니다.

```bash
 java -Xmx512M -jar `dirname $0`/sbt-launch.jar "$@"
```

* 자세한 것은 [http://code.google.com/p/simple-build-tool/wiki/Setup](http://code.google.com/p/simple-build-tool/wiki/Setup) 의 Launching Sbt 참고. 

## SBT 프로젝트 시작하기 

* 특정 디렉토리에서 sbt을 실행하면 sbt는 프로젝트를 생성할것인지 물어봅니다. 
