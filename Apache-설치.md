1. 아파치 이미지 다운로드
`$ docker pull httpd:latest` 

2. 아파치 실행
` $ docker run -d --name apache -p 8080:80 httpd`

* -d: detached mode. 백그라운드 모드(필수, 서버니까)
* --name: 컨테이너에 이름을 붙인다 (있으면 편함)
* -p: [호스트 포트]:[컨테이너 포트]. 포트포워딩한다. (필수, 서버니까)

***


