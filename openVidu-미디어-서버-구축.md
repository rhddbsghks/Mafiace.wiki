# openVidu
화상채팅 기능을 쉽게 추가할 수 있도록 해주는 오픈소스 플랫폼. 웹 RTC 미디어 서버를 구현하는 데 소모되는 리소스를 절약해주기 때문에 빠르게 실시간 화상채팅을 구현할 수 있다.

Kurento 미디어 서버를 한번 더 래핑하여 구현하였기 때문에 사용자는 내부 구현을 전혀 몰라도 되고 여러 API를 제공하기 때문에 클라이언트에서 코드를 손쉽게 커스터마이징할 수 있다.

<br>

![image](https://lab.ssafy.com/s06-webmobile1-sub2/S06P12A602/-/wikis/uploads/36d2dbf3497d8d11e9c68188b9d30974/image.png)

<br>

Back-End에서는 세션/토큰 등 화상채팅을 관리한다. 공식 홈페이지에 있는 코드들 그냥 가져다 쓰면 된다.

Front-End에서는 OpenVidu Browser 라이브러리를 사용해 화상채팅 생성, 참여 등을 이용할 수 있고 커스터마이징을 손쉽게 할 수 있다.

<br>

<br>

# openVidu 미디어 서버 구축

1. 먼저 docker와 docker-compse가 설치되어 있어야 한다.

2. 다음 명령어로 openVidu server를 설치한다. /opt 디렉터리에 설치가 권장된다.
``` bash
curl https://s3-eu-west-1.amazonaws.com/aws.openvidu.io/install_openvidu_latest.sh | bash
```


3. .env를 열어 DOMAIN_OR_PUBLIC_IP, OPENVIDU_SECRET, CERTIFICATE_TYPE을 설정해준다. 인증타입 같은 경우에는 selfsigned, owncert, letsencrypt이 있는데 selfsigned은 배포에는 권장되지 않고, owncert는 인증서파일이 있어야한다. 도메인이 있다면 letsencrypt로 하면 됨.

``` bash
   cd /opt/openvidu
   vi .env
   ```
![image](uploads/f44f8af856eb7005e88dff9314808c5f/image.png)

4. 로컬에서 도메인 접속 확인과 미디어 서버 세션 테스트
![image](uploads/b4d0cf3d884f6633cbd7eef33159b229/image.png)
![image](uploads/b6988b2f94ddc9e72b57ef1637ca8917/image.png)

<br>

<br>

참고: https://docs.openvidu.io/en/stable/deployment/ce/on-premises/