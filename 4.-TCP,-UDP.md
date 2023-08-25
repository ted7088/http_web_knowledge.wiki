## 인터넷 프로토콜 스택의 4계층
![image](https://github.com/ted7088/http_web_knowledge/assets/37731981/7cfba8ea-37cc-41f5-a123-3902c95fc93e)
## 프로토콜 계층
![image](https://github.com/ted7088/http_web_knowledge/assets/37731981/d2f2810b-52ed-4b78-b2e6-739d35a8e98b)
## TCP/IP 패킷 정보
![image](https://github.com/ted7088/http_web_knowledge/assets/37731981/ab5b19ac-bc75-431f-8620-9f7a776cf21d)

## TCP 특징
전송 제어 프로토콜 

1. 연결지향 - TCP  3 way handshake(가상연결)
2. 데이터 전달 보증
3. 순서 보장
4. 신뢰 할 수 있는 프로토콜
5. 현재는 대부분 TCP 사용

## TCP 3way handshake
![image](https://github.com/ted7088/http_web_knowledge/assets/37731981/5bad1926-689c-40c1-9312-93086b4cedae)

## TCP는 순서를 보장한다
![image](https://github.com/ted7088/http_web_knowledge/assets/37731981/b0e55de1-68f9-4d62-b29f-07a6d7e84b1d)

전송 제어 정보, 검증 제어 정보가 있기 때문에 순서 보장이 가능하다.

## UDP 특징
하얀 도화지에 비유 (기능이 거의 없음)
TCP 3way handshake 같은 것도 없음
순서도 보장하지 않음
데이터도 전달 보증이 안됨

정리 - ip와 거의 같다. 포트만 추가함 체크섬 정도만 추가
TCP 와 다르게 장점은 전송 속도가 많이 빠르다.

인터넷 대부분은 TCP 그러나 요새는 또 다시 UDP가 뜨고 있는 추세