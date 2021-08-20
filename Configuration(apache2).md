## apache2 설치   
1. apt 업데이트   
$ sudo apt-get update   
2. apache2 설치   
$ sudo apt-get install -y apache2
3. apache2 버전 확인
$ apache2 -v   
server version : Apache/2.4.41 (Ubuntu)
 
## /etc/apache2/apache2.conf 설정  
* 디렉토리 인덱싱 차단

: 디렉토리 인덱싱(=디렉토리 브라우징)은 웹서버가 디렉토리 목록을 노출하는 것이다. 이를 통해 공격자가 서버의 구조, 파일의 호출 방식을 파악하여 공격할 수 있다.
1. <Directory (경로)> Options의 indexes 제거  
2. Options Indexes FollowSymLinks ->
    Options FollowSymLinks   
3. 이후 (경로)와 하위 디렉터리는 디렉토리 인덱싱을 시도할 시 에러를 출력
  
* 심볼릭 링크 차단

: 심볼링 링크는 윈도우즈의 '바로가기' 기능 처럼 단순히 원본파일을 가리키도록 링크만 연결 시켜둔 것이다. 이 심볼릭 링크 파일을 수정하면 원본 파일도 수정이 되기 때문에 차단이 필요하다.
1. <Directory (경로)> Options의 FollowSymLinks 제거  
2. Options FollowSymLinks -> Options None  
3. 이후 심볼릭 링크로 서버 루트 위의 파일을 열람할 수 없게 된다.  

* HTTP Method 제한

: PUT, DELETE와 같은 HTTP 메서드는 웹 서버에서 파일을 생성하거나 삭제할 수 있으므로 필요한 메서드만 사용하여야 한다.
1. <Directory (경로)>에 다음과 같은 구문을 추가  
\<Limit GET POST>  
Order deny,allow  
Allow from all  
\</Limit>  
\<LimitExcept GET POST>  
Order deny,allow  
Deny from all  
\</LimitExcept>  
>Limit 옵션은 해당 메소드에 대한 설정이고
LimitExcept는 해당 메소드를 제외한 메소드에 대한 설정이다.

2. 이후 Get POST 메소드만 허용하고 이외의 메소드는 거부한다.  

## /etc/apache2/conf-available/security.conf 설정
* 서버 버전정보 노출 차단   
1. ServerTokens OS -> ServerTokens Prod 로 변경  
(ServerTokens 설정은 HTTP response의 HTTP Header에 노출되는 서버 정보를 얼마나 보여줄 것인가를 설정할 수 있다.)
![서버정보](https://user-images.githubusercontent.com/87656523/130168391-2f7b476f-0c3e-494f-ada8-273d1d9cc409.PNG)   
2. 이후 OS : Apache/2.4.18 (Ubuntu)로 노출되는 서버 정보가  Prod : Apache로 변경된다.  

## /etc/apache2/sites-available/000-default.conf 설정  
* 프록시 설정
1. $ sudo a2enmod proxy (연결을 리다이렉션하기 위한 기본 Apache 모듈)
2. $ sudo a2enmod proxy_http (HTTP 연결 프록시에 대해 지원을 추가)
3. $ sudo systemctl restart apache2 (아파치 재시작)
4. 000-default.conf 파일에서 다음과 같이 추가한다.  
\<VirtualHost *:80>  
    ProxyPreserveHost On  

    ProxyPass /test http://10.0.4.25:8080/  
    ProxyPassReverse /test http://10.0.4.25:8080/  
\</VirtualHost>
>proxyPreserveHost On : HTTP 요청 헤더의 Host: 부분을 유지하는 옵션이다.                        
proxypass /<이곳에 경로를 설정해도 된다 ex) 위 세팅을 기준으로 설명했을 때, 외부에서 들어온 http://10.0.0.10/test 요청을  http://10.0.4.25:8080/로 redirection 해준다                                       
proxypassReverse /<이곳에 경로를 설정해도 된다 ex) 위의 것과 기능은 동일하지만, 내부에서 리다이렉트가 일어났을때 생성되는 URL의 도메인이 http://10.0.4.25:8080/ 이 되버리기 때문에 이를 다시 http://10.0.0.10 으로 redirection 해준다
  
* 에러페이지 설정  
1. 에러 코드와 에러 페이지에 있는 내용은 공격자에게 서버에 대한 정보를 제공하고 2차적인 공격을 할 수 있게 해주는 정보가 된다.  
2. 설정파일에서 ErrorDocument 옵션을 다음과 같이 추가한다.  
ErrorDocument 404 /404.html  
ErrorDocument 403 /403.html
3. 이후 404에러 또는 403 에러가 발생 시 404.html 또는 403.html 파일을 보여준다

> 404 error : HTTP 404 또는 찾을 수 없습니다, Not found 오류 메시지는 클라이언트가 서버와 통신할 수는 있지만 서버가 요청한 바를 찾을 수 없다는 것을 가리키는 HTTP 표준 응답 코드이다.                                                
403 error : HTTP 403, 403 Forbidden은 서버가 허용하지 않는 웹 페이지나 미디어를 사용자가 요청할 때 웹 서버가 반환하는 HTTP 상태 코드이다. 다시 말해, 클라이언트가 서버에 도달할 수 있어도 서버가 페이지 접근 허용을 거부했다는 것을 뜻한다.

## References
* Glossary - Application Security Terminology, https://www.whitehatsec.com/glossary/content/directory-indexing 
* 해킹 비밀 노트 - apache 디렉터리 인덱싱 제거 및 http method 제한, https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=crehacktive3&logNo=220976096674
* Geundi - 레이스 컨디션(Race Condition), https://geundi.tistory.com/48
* Server - 아파치 보안 설정, https://blog.limelee.xyz/entry/%EC%95%84%ED%8C%8C%EC%B9%98%EB%B3%B4%EC%95%88%EC%84%A4%EC%A0%95
* https://ko.wikipedia.org/wiki/HTTP_403
* https://ko.wikipedia.org/wiki/HTTP_404
*https://velog.io/@always0ne/Proxy-Pass%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%98%EC%97%AC-Apache-Web-Server%EC%97%90-WAS-%EC%97%B0%EB%8F%99%ED%95%98%EA%B8%B0