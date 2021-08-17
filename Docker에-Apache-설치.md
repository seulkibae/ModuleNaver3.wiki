WEB 이름 
> module3-WEB.docker  
 
VMs 위치
>  C:\APIServer\

서버 엔진
> Apache Tomcat 8.x(미정)  

포트 번호 
> 80

호출 방식  
> GET

## 1. sudo apt update
![sudo apt update](https://user-images.githubusercontent.com/87625593/129687449-3e27aaac-df80-413e-8bb6-d491614002b7.jpg)

## 2. 컨테이너 생성
![2](https://user-images.githubusercontent.com/87625593/129688020-5a449efc-731a-4fdd-a0e3-211b3906a13b.jpg)
TCP 포트는 80번으로 호스트와 매칭, 터미널 접속(-t)해서 입출력(-i) 가능하도록 설정  
컨테이너 이름은(--name) 'module3.WEB'으로 지정. 컨테이너가 시작할떄는 bash 쉘(/bin/bash)을 사용하도록 설정

## 3. 'module3.WEB' 컨테이너 접속 후 패키지 최신 업데이트
![3](https://user-images.githubusercontent.com/87625593/129689033-53df93ca-8dd3-4be0-a40d-c839e45d32e4.jpg)

## 4. 네트워크 기본 환경설정 도구 net-tools 설치
![4](https://user-images.githubusercontent.com/87625593/129689325-8c0755e7-fc2a-4b45-9a45-727f63e2f05b.jpg)

## 5. Apache 웹서버 설치(apt-get install apache)
![5](https://user-images.githubusercontent.com/87625593/129689717-4929dc7f-4e5a-416e-a223-b33193443730.jpg)
Y를 눌러 나머지 설치 진행
![6](https://user-images.githubusercontent.com/87625593/129689990-6b88c718-2975-4e7f-8373-4441d92a66d7.jpg)
지리코드 : 6. Asia, 나라코드 : 69. Seoul 선택

## 6. Apache 설치 확인
![7](https://user-images.githubusercontent.com/87625593/129690361-66563c01-4a44-46a6-b7a4-e1154873c654.jpg)