## TCP, UDP 란?

> 데이터를 보내기 위해 사용하는 프로토콜

> ![image](https://github.com/ksu1013/ksu1013/assets/124007756/e51c9552-65b1-4cb7-ad12-045bff008282)

## TCP(Transmission Control Protocol)란?

>  인터넷상에서 데이터를 메세지의 형태로 보내기 위해 IP와 함께 사용하는 프로토콜
> ![image](https://github.com/ksu1013/ksu1013/assets/124007756/2fb6cb13-d95a-49ee-b020-e22a5980b5c2)
> ![image](https://github.com/ksu1013/ksu1013/assets/124007756/d81bba46-4708-4b4b-b825-a99a65626137)

## TCP 특징

> 연결 지향 방식으로 패킷 교환 방식을 사용한다(가상 회선 방식이 아님).

> 3-way handshaking과정을 통해 연결을 설정하고 4-way handshaking을 통해 해제한다.

> 흐름 제어 및 혼잡 제어.

> 높은 신뢰성을 보장한다.

> UDP보다 속도가 느리다.

> 전이중(Full-Duplex), 점대점(Point to Point) 방식.

## UDP(User Datagram Protocol) 란?

> 데이터를 데이터그램 단위로 처리하는 프로토콜

## UDP 특징

> 비연결형 서비스로 데이터그램 방식을 제공한다

> 정보를 주고 받을 때 정보를 보내거나 받는다는 신호절차를 거치지 않는다.

> UDP헤더의 CheckSum 필드를 통해 최소한의 오류만 검출한다.

> 신뢰성이 낮다

> TCP보다 속도가 빠르다

## TCP 와 UDP 비교

> ![image](https://github.com/ksu1013/ksu1013/assets/124007756/ce9def3a-0fad-4ad8-943d-2062d8ba0802)


