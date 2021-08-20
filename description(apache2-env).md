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

* mods-enabled  
각각 모듈, 전역 구성 조각 파일 또는 가상 호스트 구성을 관리하는 특정 구성 조각 파일이 포함  
각 *-available/ 디렉터리는 사용 가능한 구성 파일에 대응되는 심볼릭 링크 파일을 구성하여 활성화 할 수 있다.  


