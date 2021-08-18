## VM 설정
* VM 이름 : ubuntu20-WAS
* VM 세대 : 2
* 가상 메모리 : 4기가(4096MB) 동적 메모리 사용하지 않음
* 가상 스위치 NIC-01 사용
* 가상머신 위치 : C:\Hyper\VMs\
* 가상 하드디스크 이름 : ubuntu20-WAS.vhdx
* 가상 하드디스크 위치 : C:\HyperV\VHDX\
* 가상 하드디스크 용량 : 30기가
* 운영체제 : Ubuntu 20.04.2 AMD64
* 언어 : English
* 키보드 : korean
* 자동 검사점 해제
* 보안부팅 사용안함


## IP 설정
* Subnet : 10.0.0.0/16
* Address : 10.0.4.25
* Gateway : 10.0.0.254
* Name Server : 168.126.63.1, 168.126.63.2
* Search domains : 168.126.63.1, 168.126.63.2


## Profile
* User name : infosec-was
* Server name : infosec-was01
* Login user name : infosec
* Login password : Pa$$w0rd
* Install SSH