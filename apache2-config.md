### apache2 설치   
1. apt 업데이트   
$ sudo apt-get update   
2. apache2 설치   
$ sudo apt-get install -y apache2
3. apache2 버전 확인
$ apache2 -v   
server version : Apache/2.4.41 (Ubuntu)

### apache2 configure
* 서버 버전정보 노출 차단   
1. $ sudo vi /etc/apache2/conf-available/security.conf   
2. ServerTokens OS -> ServerTokens Prod 로 변경  
(ServerTokens 설정은 HTTP response의 HTTP Header에 노출되는 서버 정보를 얼마나 보여줄 것인가를 설정할 수 있다.)   
(OS : Apache/2.4.18 (Ubuntu) , Prod : Apache)   
* 디렉토리 인덱싱 차단
1. $ sudo vi /etc/apache2/apache2.conf   
2. indexes 제거  
\<변경전>  
    <Directory /var/www/>  
    Options Indexes FollowSymLinks  
    AllowOverride None  
    Require All granted  
\</Director>  
\<변경후>  
    \<Directory /var/www/>  
    Options FollowSymLinks  
    AllowOverride None  
    Require All granted  
\</Director>  
* 