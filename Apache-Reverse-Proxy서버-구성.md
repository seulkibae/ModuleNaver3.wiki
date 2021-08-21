1. Dockerfile작성 
<img width="962" alt="그림1" src="https://user-images.githubusercontent.com/87625548/130323458-900a1126-f7a1-4f57-9f8a-2511f5be6ee2.png">

***

2. httpd.conf작성  
프록시서버로 구성하기 위해 필요한 모듈을 설치할 수 있는 아파치 설정 파일이다.
필요한 모듈에 대해 주석을 해제한다. Dockfile 과 같은 경로에 위치시킨다.
![그림2](https://user-images.githubusercontent.com/87625548/130323528-f9839434-85ce-471c-8854-7bbbc378d5d6.png)

***

3.`mkdir -p /apps/docker/apacheconf/sites`  
   `mkdir -p /apps/docker/apacheconf/htmlfiles`  
    위 명령어를 통해 우분투에 디렉토리를 만들고 각각의 디렉토리에 module3.conf, index.html 파일을 만든다.

***
4. module3.conf파일 작성  
![그림3](https://user-images.githubusercontent.com/87625548/130323719-58ce4639-4e1e-4e6c-b715-35ea98227f5a.png)  
![그림4](https://user-images.githubusercontent.com/87625548/130323944-569b5803-9840-46aa-9d96-b0eba05eb810.png)  
서버 주소로 접속했을 때 내가 만든 html 파일로 연결하기 위한 파일이다.

***
5. index.html  
![그림5](https://user-images.githubusercontent.com/87625548/130324046-0f9f117a-0103-4534-9aea-dbc48195af9e.png)
![그림6](https://user-images.githubusercontent.com/87625548/130324095-6a6436e5-aec7-4c5f-adb2-4a6ee40671a3.png)  

***

6. `docker container run \
--publish 90:80 \
-d --name apacheserver \
-v /apps/docker/apacheconf/sites:/usr/local/apache2/conf/sites \
-v /apps/docker/apacheconf/htmlfiles:/usr/local/apache2/module3 \
web`
위 명령어를 통해 visual studio code에 작성한 Dockfile과 우분투에 작성한 파일을 연결해서 컨테이너를 실행시킨다.


***
7. 결과 확인  
![그림7](https://user-images.githubusercontent.com/87625548/130324248-33b31a40-a4d4-4653-919c-e37bef883e69.png)
http://module.com:90 으로 접속했을 때 위와 같은 결과가 나오길 기대했지만 실행된 컨테이너에 접속하면 아래와 같은 결과가 나옴. (http://module.com:90에 접속하면 해당페이지가 없다고 나옴.)
![그림8](https://user-images.githubusercontent.com/87625548/130324309-add82306-10b7-48d1-bfbb-6f9e0ce2778d.png)  

***

참고사이트:https://www.middlewareinventory.com/blog/docker-reverse-proxy-example/