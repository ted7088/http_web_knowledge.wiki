![image](https://github.com/ted7088/http_web_knowledge/assets/37731981/2538d2d1-5e1f-4dd5-a066-7ce308bace71)
IP 라는 주소에 데이터를 전달
패킷 단위로 통신 단위로 데이터 전달

출발지 , 목적지 설정

## ip 프로토콜의 한계

1. 비연결성 
패킷을 받을 대상이 없거나 서비스 불가능 상태여도 패킷 전송
![image](https://github.com/ted7088/http_web_knowledge/assets/37731981/6e393b4e-bc5f-4614-b015-44d7b8c1b33c)

2. 비신뢰성
중간에 패킷이 사라지면?
![image](https://github.com/ted7088/http_web_knowledge/assets/37731981/1319088b-d445-4d74-ad38-34db876d5656)

패킷이 순서대로 안오면?
![image](https://github.com/ted7088/http_web_knowledge/assets/37731981/eaa1ac2a-d4e3-4907-aa25-0ec3a8a1c48f)

3. 프로그램 구분
같은 ip를 사용하는 서버에서 통신하는 애플리케이션이 둘 이상이면?


# 이러한 문제들을 해결해 주는게 TCP UDP
