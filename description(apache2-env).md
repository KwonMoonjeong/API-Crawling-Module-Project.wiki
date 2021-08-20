## Apache2 환경 설정 디렉터리
    /etc/apache2/
    |-- apache2.conf
    |    `--  ports.conf
    |-- mods-enabled
    |    |-- *.load
    |    `-- *.conf
    |-- conf-enabled
    |    `-- *.conf
     `-- sites-enabled
         `-- *.conf

* apache2.conf  
기본 구성 파일, 웹 서버를 시작할 때 이 파일을 포함하여 나머지 모든 구성 파일을 모두 모아 읽은 다음 구동

* ports.conf  
필수적인 기본 구성 파일, 이 파일에서 요청되는 연결을 위한 수신 포트 설정

* mods-enabled, conf-enabled, sites-enabled  
각각 모듈, 전역 구성 조각 파일 또는 가상 호스트 구성을 관리하는 특정 구성 조각 파일이 포함  
각 *-available/ 디렉터리는 사용 가능한 구성 파일에 대응되는 심볼릭 링크 파일을 구성하여 활성화 할 수 있다.  

## apache2.conf 지시어 설명서  

* ServerRoot "/etc/apache2"  
단순히 서버 설치 디렉터리 의미뿐만 아니라 Apache2 서버의 구성 설정, 오류정보, 로그 기록 파일의 위치를 설정한다. (파일 내에는 주석처리 되어있지만 기본 값으로 /etc/apache2이다.)  

* Mutex file:${APACHE_LOCK_DIR} default   
구문 : (Mutex mechanism [default|mutex-name] ... [OmitPID])  
httpd 및 모듈이 리소스에 대한 엑세스를 직렬화하는 데 사용하는 메커니즘과 추가적으로 잠금 파일 위치를 설정할 때 사용한다. (특별한 이유가 없다면 따로 설정하지 않는 것을 권장)  

* DefaultRuntimeDir ${APACHE_RUN_DIR}  
기본 런타임 디렉터리를 APACHE_RUN_DIR 변수에서 지정한 값으로 지정한다.    
APACHE_RUN_DIR 변수는 envvars 파일에 설정되어 있다.  
기본 값은 export APACHE_RUN_DIR=/var/run/apache2$SUFFIX  

* PidFile ${APACHE_PID_FILE}  
서버가 시작될 때 프로세스 식별 번호를 기록하는 파일을 지정한다.  
이 변수 내용은 envvars에 설정해서 사용한다.  

* Timeout 300  
서버와 클라이언트 간의 전송 및 수신 최대 대기 시간을 설정한다. 단위는 '초'이다. 설정 시간 내에 어떤 응답도 발생하지 않으면 연결을 끊는다.  

* KeepAlive On
http 지속적 연결(persistent connection) 여부를 설정한다.  
3-way handshake 연결 할 때 하나의 오청마다 일일이 연결하고 끊기를 반복해서 불필요한 자원을 낭비한다. 
이를 보완하고자 keepAlive 기능을 사용하면 한번 연결된 커넥션을 재사용함으로 써 시간과 자원을 아낄 수 있다.  

* MaxKeepAliveRequest 100  
KeepAlive가 활성화 되어 있을 때 지속적 연결 중에 연결 당 허용할 최대 요청 수이다. 무제한을 허용하고 싶으면 0으로 설정하면 된다.  

* KeepAliveTimeout 5  
서버가 지속적 연결에 대한 후속 요청을 기다리는 시간이다.  
Apache 서버가 연결을 닫기 전에 동일한 연결에서 동일한 클라이언트의 후속 요청을 기다리는 시간(초)를 설정한다.  

* User ${APACHE_RUN_USER}, Group ${APACHE_RUN_GROUP}  
서버가 요청에 응답 할 사용자 ID와 그룹 ID를 설정한다.  
사용자는 의도치 않게 보인 파일에 엑세스할 수 있는 권한이 없어야 하며, HTTP 요청에 적합하지 않은 코드를 실행할 수 없어야 한다.  
서버 관리자는 서버 실행을 위해 특별히 새 사용자 및 그룹을 설정하는 것이 좋다.  

* HostnameLookups Off  
DNS 조회를 활성화하여 서버에 접속을 요청하는 클라이언트 호스트 이름을 기록한다.  
방문자들에 대한 접근은 /var/log/apache2/access.log에 기록된다.  
만약 설정이 On인 경우 IP에 대하여 DNS 질의를 하게 된다.(성능을 떨어뜨릴 수 있다.)  

* ErrorLog ${APACHE_LOG_DIR}/error.log  
서버의 오류를 APACHE_LOG_DIR 변수가 지정한 디렉터리 안의 error.log 파일에 기록한다.

* LogLevel warn  
오류 로그에 기록되는 메시지의 상세 정도를 조정한다.  

|Level|설명|
|---|---|
|emerg|최고 위험 등급의 긴급 상황 발생 시|
|alert|즉시 문제 해결 조치가 필요한 상황 발생 시|
|crit|위 두 단계 정도까지는 아니지만 치명적인 시스템 문제 발생 시|
|error|오류 발생 시|
|warn|주의가 필요한 문제 발생 시|
|notice|일반적이긴 하지만 꽤 중요한 상황 발생시|
|info|서버 운용 상 필요한 정보 제공 필요 시|
|debug|디버깅 작업 수준|
|trace1|추적 메시지|
|trace2|추적 메시지

* IncludeOptional mods-enalbed/*.load  
서버 구성 파일 내에서 다른 구성 파일(주로 모듈 등)을 포함 할 수 있다.

* Include ports.conf  
수신할 포트 목록 설정을 인클루드한다.  

* <Directory (경로)> 지시어들 </Directory>  
options FollowSymLinks : 심볼릭 링크 허용  
AllowOverride None : 엑세스 인증 파일 무시, AccessFileName에 지정된 파일(일반적으로 .htaccess<분산구성파일>)을 액세스 인증 파일로 인정하지 않아 해당 파일을 새로운 접근 인증 방식으로 재정의하지 않는다. 보안 등을 위해 아주 제한적인 접근만을 허용할 때에 사용한다.  
Require all denied : 해당 디렉터리에 대한 모든 접근을 거부한다.  
Require all granted : 해당 디렉터리에 대한 모든 접근을 허용한다.  

* AccessFileName .htaccess  
서버가 어떤 문서에 대한 요청을 처리를 할 때 해당 문서 경로의 디렉터리마다 AccessFileName 지시어에 지정된 환경설정 파일을 찾아 가장 가까운 첫 번째 파일을 적용한다.  

* <FilesMatch "^\.ht"> Require all denied </FilesMatch>  
클라이언트가 'ht'로 시작하는 모든 파일에 대한 접근을 거부한다.  

* LogFormat 
로그 파일에 사용할 형식을 설정한다.  

|형식|설명|
|---|---|
|%h|원격 호스트네임|
|%l|연격 로그네임|
|%u|요청이 인증된 원격 사용자|
|%t|수신한 요청 시각|
|%r|요청의 첫 줄|
|%s|상태|
|%O|헤더를 포함한 전송 바이트 수|
|%b|HTTP 헤더를 제외한 응답 크기 (바이트)|

* IncludeOptional conf-enabled/*.conf  
서버 구동 시 읽어들여 활성화할 추가 구성 지시문을 설정한다. 










