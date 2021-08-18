## 1. 개요   
* Apache HTTP Server는 오픈 소스 소프트웨어 그룹인 아파치 소프트웨어 재단에서 만드는 웹 서버 프로그램이다. 팀 버너스 리가 만든 최초의 웹 서버 프로그램인 "NCSA HTTPd"를 기반으로 만들어졌다.   

* 팀 버너스 리의 NCSA HTTPd는 유닉스 기반으로 만들어졌기에, 아파치 HTTP 서버는 NCSA HTTPd를 리눅스에서도 돌리는 것을 목표로 만들어진 프로그램이다. 그 이후 리눅스와 함께 퍼져나갔고, 리눅스가 서버 OS의 최다 점유율을 차지하자 아파치도 자연스럽게 최다 점유율을 차지하게 되었다. 현재 거의 모든 리눅스 배포판이 이 아파치를 지원한다.   

## 2. 설명   
* 확장성 : 모듈을 통해 수많은 기능을 덧붙일 수 있다. 또한 모듈을 통해 다른 프로그램과의 연동 가능하다.   
* 빠른 속도를 내세운 NGINX라는 웹 서버가 나오면서 아파치는 위기를 맞았지만, Event MPM, 비동기식 지원 등 성능 개선 기능을 탑재한 2.4버전으로 대응하고 있다.(Nginx보다 성능면에서 부족하지만 많은 차이는 아님)   

## 3. Apache2.4 성능 향상을 위한 추가된 기능   
* Loadable MPMS : 2.2까지는 MPMs(Mulit-Processing Modules)를 사용하기 위해서 컴파일 설치를 할 때 결정지어야 했지만, 2.4이후부터 런타임에서 결정할 수 있도록 Loadable Module 기능 제공   
<Configure에서 -enable-mpms-shared 옵션 설정>   
* Event MPM : Keep Alive한 Apache의 요청을 그대로 맺어주는 것이 아니라, 요청을 처리하는 쓰레드를 따로 두어 분산된 처리   
* Asynchronous Support : 비동기 읽고/쓰기에 대한 기능을 지원   

## 4. (참고) [Apache vs Nginx](https://github.com/KwonMoonjeong/module_project1/wiki/Apache-vs-Nginx)

\<출처 : https://linux.systemv.pe.kr/apache-2-4-new-features >