  

우선, WSL 2가 설치되면 Hyper-V의 Virtual Switch로 "Internal network" 유형의 "WSL" 항목이 생기고, "제어판"의 네트워크 연결에서는 "vEthernet (WSL)" 어댑터로 나타납니다.  
따라서, WSL 2와 호스트 측의 네트워크는 "vEthernet (WSL)"에 따라 구성되는데 예를 들어 다음은 호스트 측과 "WSL 2" 측의 IP 구성을 보여줍니다.    

`ipconfig`  
![01](https://user-images.githubusercontent.com/87625547/130022260-de016459-cd9a-467a-8516-d01c2be63bf6.png)  

`ifconfig`  
![02](https://user-images.githubusercontent.com/87625547/130022448-6227220d-3f90-4bae-ab07-2188458ab9f0.png)  

하지만, 일반적인 Virtual Switch의 경우와는 다르게, WSL 스위치에 대해서는 호스트 측에서 "localhost"와 매핑할 수 있는 배려를 해두었습니다.   
이로 인해 WSL 2 내에서 TCP 서버를 (에를 들어, 15000번 포트로) 열어두었다면, 그것을 호스팅하는 Windows 10 PC에서는 "localhost:15000"으로 접속을 할 수 있습니다.

하지만, 그 반대로는, 즉 호스팅 운영체제 측에서 TCP 서버 소켓을 열고 그것을 "WSL 2" 내의 응용 프로그램에서 "localhost:15000"으로 접속하는 것은 가능하지 않습니다. 만약 WSL 2 측에서 호스트 측으로 접속하고 싶다면 원칙적으로 "vEthernet (WSL)" 스위치의 네트워크를 따라 "172.17.144.1:15000"으로 접속해야 합니다.  

문제는, 만약 일반적인 응용 프로그램을 만든다면 "172.17.144.1" 값을 쉽게 알 수 없다는 점인데, 다행히 "WSL 2"에서 호스팅하는 리눅스에서는 resolv.conf에 이를 기록해 둔다고 합니다.    

`cat /etc/resolv.conf`
![03](https://user-images.githubusercontent.com/87625547/130022801-80436fcc-cec2-4a55-a086-3fabe1f6f565.png)  

인터넷에서 "WSL 2"로 접근하려면 어떻게 해야 할까요? 기본적으로 **"vEthernet (WSL)"이 구성한 네트워크는 "internal" 유형**이므로 외부에서 접근할 수 있는 방법이 없습니다.  
 대신 호스트 측에 포트 포워딩을 설정해 "WSL 2"로의 접근을 가능하게 만드는데요, 예를 들어, "15000" 포트로 Listen 하는 프로그램을 WSL 2에 실행한 경우, 그것을 호스트 측의 IP로 접근하고 싶다면 다음과 같은 설정을 하면 됩니다.  

`netsh interface portproxy add v4tov4 listenport=15000 listenaddress=0.0.0.0 connectport=15000 connectaddress=172.17.144.1`  

`netsh interface portproxy show v4tov4`
![06](https://user-images.githubusercontent.com/87625547/130023013-1536185f-1269-43b2-ae6a-e897a335e232.png)  

> temp로 접근하는 방법   
`$env:TEMP`  
![04](https://user-images.githubusercontent.com/87625547/130023066-cf25fa5c-c021-476d-94d7-e469fbe2055c.png)  
![05](https://user-images.githubusercontent.com/87625547/130023457-61c74caa-474c-49ff-abfc-fd507b15ddbd.png)  

삭제는 이렇게!  
`netsh interface portproxy delete v4tov4 listenport=15000 listenaddress=0.0.0.0`
 
***

> 참고사이트  
https://www.sysnet.pe.kr/2/0/12347