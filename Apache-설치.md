1. 아파치 이미지 다운로드
`$ docker pull httpd:latest` 
![그림1](https://user-images.githubusercontent.com/87625548/129691823-ed1f0182-b3e3-42a4-a50b-38931851205f.png)
2. 아파치 실행
` $ docker run -d --name apache -p 80:80 httpd`
![그림2](https://user-images.githubusercontent.com/87625548/129692158-353da43f-ee84-4f0b-ab90-43f86fd48cf3.png)


* -d: detached mode. 백그라운드 모드(필수, 서버니까)
* --name: 컨테이너에 이름을 붙인다 (있으면 편함)
* -p: [호스트 포트]:[컨테이너 포트]. 포트포워딩한다. (필수, 서버니까)

***
서버가 작동하는 것을 확인할 수 있다.
![그림3](https://user-images.githubusercontent.com/87625548/129692544-3d52752a-5eff-408b-b759-d65e40046577.png)



GitHub에서 Apache 다운로드하여 사용함