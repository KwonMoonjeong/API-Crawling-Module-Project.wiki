## 파이썬 설치
1. `$ sudo apt update`  
2. `$ sudo apt-get install python3.8`
3. `$ python3 --verison ` 
## 파이썬 버전 관리 ( 파이썬 3.8버전 이외의 버전이 설치된 경우)  
1. `$ sudo update-alternatives --config python` 을 입력하면 python 버전을 변경 가능하다.   
(update-alternatives: error: no alternatives for python : python에 대한 alternative가 설정된것이 없음을 알리는 error)  

2. --install [symbolic link path] python [real path] number 명령어를 이용해 버전 등록  
` $ sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.8. 1 ` 
(python 위치 확인 : whereis python)

## 파이썬 alias 사용 (python3을 python으로 간단하게 사용하기 위함이다.)
1. 홈 디렉토리로 이동 (ex cd /home/infosec)
2. vi .bashrc (.bashrc는 bash에서 작업할 때마다 수행되는 파일)
3. alias python='python3' 추가
4. 저장

