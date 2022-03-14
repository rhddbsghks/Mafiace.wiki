# Web Socket이란?

> 기존의 단방향 HTTP 프로토콜과 호환되어 양방향 통신을 제공하기 위해 개발된 프로토콜.

> 일반 Socket통신과 달리 HTTP 80 Port를 사용하므로 방화벽에 제약이 없으며 통상 WebSocket으로 불린다.

> 접속까지는 HTTP 프로토콜을 이용하고, 그 이후 통신은 자체적인 WebSocket 프로토콜로 통신하게 된다.

# Web Socket의 특징

1. HTTP 통신의 단점 개선
2. 영구적 양방향 통신
3. HTML5의 주요 API
4. HTTP 프로토콜을 기반으로 하는 웹 브라우저의 웹 서버간 양방향 통신을 지원하기 위한 표준
5. Client/Server가 실시간으로 데이터를 주고 받을 수 있음

# 기본세팅
백엔드의 build.gradle에

`implementation("org.springframework.boot:spring-boot-starter-websocket")` 추가

프론트엔드의 package.json에

`
"react-stomp": "^5.1.0",
"sockjs-client": "^1.5.2"
` 추가

# STOMP(Simple Text Oriented Messaging Protocol)

- 메세징 전송을 효율적으로 하기 위해 탄생한 프로토콜
- 기본적으로 Publisher와 Subscriber 구조로 되어있어 메세지를 전송하고 메세지를 받아 처리하는 부분이 확실히 정해져 있기 때문에 개발자 입장에서 명확하게 인지하고 개발할 수 있음
- pub / sub란 메세지를 공급하는 주체와 소비하는 주체를 분리해 제공하는 메세징 방법

> 채팅방 생성 : pub / sub 구현을 위한 Topic이 생성됨

> 채팅방 입장 : 해당 채팅방의 Topic 구독

> 채팅방에서 메세지를 송수신 : 해당 Topic으로 메세지를 송신(pub), 메세지를 수신(sub)