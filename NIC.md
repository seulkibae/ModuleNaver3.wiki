## VMs NIC 설정

vEthernet(WSL) TCP/IPv4 
 

> Subnet : 172.17.xxx.xx/23   
> Address : 172.17.xxx.xxx(CIDR 범위 내 하나 지정)  
> Gateway : 172.17.xxx.xxx(WSL IP)  
> Name servers : 172.17.112.1  


Wi-Fi 공유 속성  
> 홈 네트워킹 연결 : vEthernet(WSL) 

ubuntu20.04 설정  
> 네트워크 어댑터 가상 스위치 WSL 사용

***
## ubuntu20.04 NIC 설정

IPv4 Method  
> IP : 172.17.XXX.XXX  
> 서브넷 마스크 : 255.255.254.0

