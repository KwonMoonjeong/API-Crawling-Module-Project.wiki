## Proxy

- 프록시 서버(영어: proxy server 프록시 서버)는 클라이언트가 자신을 통해서 다른 네트워크 서비스에 간접적으로 접속할 수 있게 해 주는 컴퓨터 시스템이나 응용 프로그램을 가리킨다. 서버와 클라이언트 사이에 중계기로서 대리로 통신을 수행하는 것을 가리켜 '프록시', 그 중계 기능을 하는 것을 프록시 서버라고 부른다.
- 서버가 클라이언트에 직접 연결되지 않기 때문에 보안상 좀 더 안전하고, 접속량이 증가할 때 이를 분산할 수 있게 해준다.


## Forward Proxy

![image](https://user-images.githubusercontent.com/87656523/129819635-0a0cfda9-5410-4301-ab9b-23bb74d722a1.png)
- 포워드 프록시는 클라이언트가 내부망에, 접속하고자 하는 서버가 외부에 있을 때 사용자가 google.com 에 연결하려고 하면 사용자 PC 가 직접 연결하는 게 아니라 포워드 프록시 서버가 요청을 받아서  google.com 에 연결하여 그 결과를 클라이언트에 전달(forward) 해주는 것이다. 포워드 프록시는 대개 캐슁 기능이 있으므로 자주 사용되는 컨텐츠라면 월등한 성능 향상을 가져올 수 있으며 정해진 사이트만 연결하게 설정하는 등 웹 사용 환경을 제한할수 있으므로 보안이 매우 중요한 기업 환경 등에서 많이 사용한다.

## Reverse Proxy

![image](https://user-images.githubusercontent.com/87656523/129819728-fe269a0f-032e-4d2d-bc21-aae68947f8b0.png)

- A 라는 회사가 example.com 이라는 고객용 웹 서비스를 만들었을 경우 이를 서비스하기 위해서는 리버스 프록시에 대한 이해가 필수이다. 리버스 프록시는 클라이언트가 외부망에, 접속하고자 하는 서버가 내부에 있을 때 리버스 프록시로 웹 서버를 설정할 경우 사용자가 example.com 웹 서비스에 데이터를 요청하면 Reverse Proxy 는 이 요청을 받아서 내부 서버(보통 WAS)에서 데이터를 받은 후에 이 데이터를 사용자에게 다시 전달하게 된다.

## REFERENCE
- https://www.lesstif.com/system-admin/forward-proxy-reverse-proxy-21430345.html
- https://arclab.tistory.com/103 [Arc Lab.'s Blog][Apache] Reverse Proxy 사용하기 2016. 12. 1. 15:03

