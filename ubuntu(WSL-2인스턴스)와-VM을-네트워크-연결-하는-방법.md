###  WSL2 인스턴스와 호스트 측의 Hyper V에 운영 중인 VM과 네트워크 연결을 하는 방법  

자신의 컴퓨터에 설치된 wsl 인스턴스 상황이 아래와 같을 때  
` wsl -l -v`  
![07](https://user-images.githubusercontent.com/87625547/130029235-b5b04b27-9ee2-49da-8b67-798f657db1d2.png)  

"Ubuntu-20.04" 인스턴스는 WSL 2 버전이므로 현재 호스트에 설치한 VM(예를 들어, IP가 172.17.144.10)에 대해 ping을 하면 이렇게 막히는게 정상입니다.  
![08](https://user-images.githubusercontent.com/87625547/130029358-02d64fd1-f527-435b-8fa1-345584d71b32.png)

[호스트 측의 포트 포워딩](https://github.com/seulkibae/ModuleNaver3/wiki/WLS-2%EC%9D%98-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-%ED%86%B5%EC%8B%A0-%EB%B0%A9%EB%B2%95)으로도 WSL 2 -> VM으로의 통신 설정을 할 수 없다는 것인데요,
이 문제는 Hyper-V의 네트워크 스위치에 서로 포워딩이 가능하게 만들어 주면 된다는 것입니다.  

그리고, 기본적으로는 이러한 포워딩이 전부 비활성 상태지만,  
`Get-NetIPInterface | select ifIndex,InterfaceAlias,AddressFamily,ConnectionState,Forwarding | Sort-Object -Property IfIndex | Format-Table`  
![09](https://user-images.githubusercontent.com/87625547/130031035-1a9f1a74-1c7c-432d-aaf6-e1c4c70ea8f0.png)  


WSL 2가 속한 "vEthernet (WSL)"과 통신을 원하는 VM이 속한 스위치("vEthernet (In-NIC)")에 대해 Forwarding을 활성화시켰더니,  
`Set-NetIPInterface -ifindex 52 -Forwarding Enabled`  
`Set-NetIPInterface -ifindex 17 -Forwarding Enabled`  
`Get-NetIPInterface | select ifIndex,InterfaceAlias,AddressFamily,ConnectionState,Forwarding | Sort-Object -Property IfIndex | Format-Table`  
![14](https://user-images.githubusercontent.com/87625547/130031364-fc23ba61-14d4-44de-a6c7-6538d1187c4a.png)  

짜잔!  
![11](https://user-images.githubusercontent.com/87625547/130030154-952d4b0e-1c99-430e-8f9a-55d4d6e435af.png)  
![12](https://user-images.githubusercontent.com/87625547/130032229-11102e83-af15-4472-b516-9f7213652221.png)  
각각의 네트워크에서 상대방의 핑을 받을 수 있는걸 확인했습니다!


***
> 참고사이트  
https://www.sysnet.pe.kr/2/0/12494
