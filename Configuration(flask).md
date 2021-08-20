## 플라스크 설치

    $ sudo apt-get update  
    $ sudo apt-get -y install python3-pip  
    $ sudo pip3 install flask  
    $ flask --version        // 버전확인



## 백엔드 서버 테스트
1.backendtest.py 생성 

`$ sudo vi ~/backendtest.py  `


    from flask import Flask 
 
    app = Flask(__name__) 

    @app.route('/')  
    def home(): 
        return 'Hello World!'  


2.실행  

    $ FLASK_APP=~/backend1.py flask run --host=0.0.0.0 --port=8080 >/dev/null 2>&1 &
    $ python3 backend1.py
