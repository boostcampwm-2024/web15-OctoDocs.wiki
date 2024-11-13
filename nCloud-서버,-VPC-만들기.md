## 1. 서버 설치

- dev-server  (개발용)
    - [공인 ip] 223.130.151.78

![스크린샷 2024-11-12 16-09-25.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65aeeff6-af9c-46de-b8cd-176592427e27/e4a8ab45-96d5-4462-9eb4-7692a82d8c16/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2024-11-12_16-09-25.png)

- pub-server (배포용)
    - [공인 ip] 211.188.48.107

![스크린샷 2024-11-12 16-09-31.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65aeeff6-af9c-46de-b8cd-176592427e27/84f6913d-085c-4ff8-a09f-e65ff8bf42be/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2024-11-12_16-09-31.png)

- pri-server (DB용)
    - [사설(비공인) ip] 10.15.11.6

![스크린샷 2024-11-12 16-09-36.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65aeeff6-af9c-46de-b8cd-176592427e27/eb22498d-78c0-45f9-8b26-ec8f0dbbeb52/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2024-11-12_16-09-36.png)

## 2. ACG 설정 확인

- public, dev 서버
    - Inbound: 22 (SSH), 3389 (원격 데스크톱) → 어느 ip address에서도 해당 포트로 접근 가능
    - Outbound: 어느 ip address, port로도 가능하게 뚫어놓음(ICMP는 ping으로 연결 확인용)
    
    ![스크린샷 2024-11-12 15-38-15.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65aeeff6-af9c-46de-b8cd-176592427e27/a490173c-9684-423b-99fb-0790230fdeb8/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2024-11-12_15-38-15.png)
    
    ![스크린샷 2024-11-12 15-38-20.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65aeeff6-af9c-46de-b8cd-176592427e27/0a05e381-5105-4188-a4c1-f082af8b9ad3/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2024-11-12_15-38-20.png)
    
- private 서버
    - Inbound: 22(SSH), 5432(postgresql) → public 서버에서만 접근 가능 (dev 서버도 같은 acg라 가능은 함)
    - Outbound:
        - ICMP(ping으로 인터넷 연결 확인)
        - 일단은 ping, http, https용 포트 개방 ⇒ postgresql 서비스 처음 설치할 때 필요
    
    ![스크린샷 2024-11-12 15-44-10.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65aeeff6-af9c-46de-b8cd-176592427e27/96b2c8f3-14fe-4b58-b6d6-3c803d666e08/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2024-11-12_15-44-10.png)
    
    ![스크린샷 2024-11-12 15-44-13.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65aeeff6-af9c-46de-b8cd-176592427e27/3e5f4816-aa9e-4a40-aeb4-b2f2aee367d5/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2024-11-12_15-44-13.png)
    

## 3. Route Table 설정 확인

- public, dev 서버 서브넷 (+ 임시 NAT)
    - 인터넷 게이트웨이와 로컬 Route 존재
    
    ![스크린샷 2024-11-12 15-46-02.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65aeeff6-af9c-46de-b8cd-176592427e27/350fcb88-5fc6-4f3a-9cec-c11e83c12150/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2024-11-12_15-46-02.png)
    
    ![스크린샷 2024-11-12 15-46-07.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65aeeff6-af9c-46de-b8cd-176592427e27/e8f73431-e2b9-41c0-8e3f-23ec5c6ad47e/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2024-11-12_15-46-07.png)
    
- private 서버 서브넷
    - NAT 게이트웨이와 로컬 Route 존재
    - NAT 게이트웨이는 후에 삭제해야함
    
    ![스크린샷 2024-11-12 16-01-19.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65aeeff6-af9c-46de-b8cd-176592427e27/dee8c26f-df56-474b-b8a7-49ba208ccc46/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2024-11-12_16-01-19.png)
    
    ![스크린샷 2024-11-12 16-01-22.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65aeeff6-af9c-46de-b8cd-176592427e27/620484df-9544-45d9-96e8-bc82033f574e/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2024-11-12_16-01-22.png)
    

## 4. 서버 모두 접근 후 인터넷 접속 확인, 설정 변경

### 4-1. 접속 가이드

1. 접속 키 ssh 관리자에 추가해주기 : `ssh-add [접속 키]`

```bash
(base) ➜  pem ls
web-dev-key.pem  web15-pri-key.pem  web15-pub-key.pem
(base) ➜  pem ssh-add web-dev-key.pem
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@         WARNING: UNPROTECTED PRIVATE KEY FILE!          @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
Permissions 0664 for 'web-dev-key.pem' are too open.
It is required that your private key files are NOT accessible by others.
This private key will be ignored.
# 읽기 전용으로 권한 바꿔줌
(base) ➜  pem chmod 600 web-dev-key.pem
(base) ➜  pem ssh-add web-dev-key.pem
Identity added: web-dev-key.pem (web-dev-key.pem)

```

b. 이제 `ssh -A [ip 주소]`로 접근 가능 (-A 옵션이 key 관리)

### 4-2. 접속 명령어, ip 단축어 등록

로컬에서 접속 덜 귀찮게 하기위해 ssh config 파일 업데이트하겠음 

1. (Ubuntu 기준) 해당 파일 존재 확인

```bash
(base) ➜  ~ ls -ld .ssh/config
-rw------- 1 summerminj summerminj 188 Sep 26 19:04 .ssh/config
(base) ➜  ~ vim .ssh/config
```

b. config 파일 업데이트

```bash
Host oct-dev
    HostName 223.130.151.78
    Port 22
    User root
    ForwardAgent yes
Host oct-pub
    HostName 211.188.48.107
    Port 22
    User root
    ForwardAgent yes
```

c. 이제

`ssh oct-dev`

`ssh oct-pub`으로 접속 가능

### 4-3. 연결 확인, 비밀번호 변경

1. dev-server
- `ping [ietf.org](http://ietf.org)` 으로 인터넷 게이트웨이 연결 여부 확인
    
    ```bash
    ------------------------------------------------------------------------------------------------------------
                            //                            //
       //////      //////  //    ////    //    //    //////
      //    //  //        //  //    //  //    //  //    //
     //    //  //        //  //    //  //    //  //    //
    //    //    //////  //    ////      //////    //////
    
    Welcome to Naver Cloud Platform Server!
    Authorized access only!
    If you are not authorized to access this system, disconnect now!
    ------------------------------------------------------------------------------------------------------------
    root@dev-server:~# ping ietf.org
    PING ietf.org (104.16.45.99) 56(84) bytes of data.
    64 bytes from 104.16.45.99 (104.16.45.99): icmp_seq=1 ttl=58 time=5.56 ms
    64 bytes from 104.16.45.99 (104.16.45.99): icmp_seq=2 ttl=58 time=2.39 ms
    64 bytes from 104.16.45.99 (104.16.45.99): icmp_seq=3 ttl=58 time=2.46 ms
    ^C
    --- ietf.org ping statistics ---
    
    ```
    
- `passwd` 로 비밀번호 좀 쉽게 변경

b. pub-server

- `ping [ietf.org](http://ietf.org)` 으로 인터넷 게이트웨이 연결 여부 확인
    
    ```bash
    ----------------------------------------
                            //                            //
       //////      //////  //    ////    //    //    //////
      //    //  //        //  //    //  //    //  //    //
     //    //  //        //  //    //  //    //  //    //
    //    //    //////  //    ////      //////    //////
    
    Welcome to Naver Cloud Platform Server!
    Authorized access only!
    If you are not authorized to access this system, disconnect now!
    ------------------------------------------------------------------------------------------------------------
    root@pub-server:~# ping ietf.org
    PING ietf.org (104.16.44.99) 56(84) bytes of data.
    64 bytes from 104.16.44.99 (104.16.44.99): icmp_seq=1 ttl=58 time=7.23 ms
    64 bytes from 104.16.44.99 (104.16.44.99): icmp_seq=2 ttl=58 time=2.27 ms
    64 bytes from 104.16.44.99 (104.16.44.99): icmp_seq=3 ttl=58 time=2.33 ms
    64 bytes from 104.16.44.99 (104.16.44.99): icmp_seq=4 ttl=58 time=2.21 ms
    ^C
    --- ietf.org ping statistics ---
    
    ```
    
- `passwd` 로 비밀번호 좀 쉽게 변경
- private 서버 접속 명령어 단축 등록
    - local → pub, dev 접속할때와 마찬가지로 설정 문서 편집

```bash
root@pub-server:~# ls -ld .ssh/config
ls: cannot access '.ssh/config': No such file or directory
root@pub-server:~# mkdir -p ~/.ssh
root@pub-server:~# touch ~/.ssh/config
root@pub-server:~# chmod 600 ~/.ssh/config
root@pub-server:~# vim ~/.ssh/config
```

```bash
Host oct-pri
        HostName 10.15.11.6
        Port 22
        User root
        ForwardAgent yes
```

이제

`ssh oct-pri`으로 접속 가능

c. pri-server

- `ping [ietf.org](http://ietf.org)` 으로 인터넷 게이트웨이 연결 여부 확인 (현재는 NAT 게이트웨이 연결되어 있어 가능해야 함)
    
    ```bash
    ----------------------------------------
                            //                            //
       //////      //////  //    ////    //    //    //////
      //    //  //        //  //    //  //    //  //    //
     //    //  //        //  //    //  //    //  //    //
    //    //    //////  //    ////      //////    //////
    
    Welcome to Naver Cloud Platform Server!
    Authorized access only!
    If you are not authorized to access this system, disconnect now!
    ------------------------------------------------------------------------------------------------------------
    \root@pri-server:~# ping ietf.org
    PING ietf.org (104.16.45.99) 56(84) bytes of data.
    64 bytes from 104.16.45.99 (104.16.45.99): icmp_seq=1 ttl=58 time=7.42 ms
    64 bytes from 104.16.45.99 (104.16.45.99): icmp_seq=2 ttl=58 time=2.49 ms
    64 bytes from 104.16.45.99 (104.16.45.99): icmp_seq=3 ttl=58 time=2.48 ms
    ^C
    --- ietf.org ping statistics ---
    
    ```
    
- `passwd` 로 비밀번호 좀 쉽게 변경

### 4-4. DB(private) server - postgresql 설치

1. PostgreSQL의 GPG 키 바이너리 형식으로(중요!!!) 저장

```bash
wget --quiet -O- https://www.postgresql.org/media/keys/ACCC4CF8.asc | gpg --dearmor -o /etc/apt/trusted.gpg.d/postgresql.gpg
```

1. apt update로 필요한 패키지 업데이트

```bash
sudo apt update
```

1. apt upgrade로 필요한 패키지 업그레이드 (서버 안정성…)

```bash
sudo apt update
```

1. 최신 버전 `apt show postgresql`로 확인 후 postgresql 설치

```bash
# 설치
root@pri-server:/# sudo apt-get -y install postgresql-14
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following packages were automatically installed and are no longer required:
...
# 메모리 관리
root@pri-server:/# sudo apt autoremove
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following packages will be REMOVED:

```

1. PostgreSQL  실행되는지 확인하기

```bash
root@pri-server:/# sudo service postgresql start
root@pri-server:/# sudo service postgresql status
● postgresql.service - PostgreSQL RDBMS
     Loaded: loaded (/lib/systemd/system/postgresql.service; enabled; ve>
     Active: active (exited) since Tue 2024-11-12 17:55:08 KST; 4min 0s >
   Main PID: 43920 (code=exited, status=0/SUCCESS)
        CPU: 1ms

Nov 12 17:55:08 pri-server systemd[1]: Starting PostgreSQL RDBMS...
Nov 12 17:55:08 pri-server systemd[1]: Finished PostgreSQL RDBMS.
lines 1-8/8 (END)
root@pri-server:/# sudo -i -u postgres
postgres@pri-server:~$ psql
psql (14.13 (Ubuntu 14.13-1.pgdg22.04+1))
Type "help" for help.

postgres=# 
postgres=# 

```

1. 일단은 비활성화시켜놓기

```bash
root@pri-server:/# sudo service postgresql stop
root@pri-server:/# sudo systemctl disable postgresql
Synchronizing state of postgresql.service with SysV service script with /lib/systemd/systemd-sysv-install.
Executing: /lib/systemd/systemd-sysv-install disable postgresql
Removed /etc/systemd/system/multi-user.target.wants/postgresql.service
```

나중에 

- user, database 설정 해놓고
- public 서버에서만 특정 포트로 접속 가능하게 보안설정해두고
- 확인해야함.. 하지만 나중에 하겠습니다 일단은 안쓰니까요

참고할 사이트: https://backendcode.tistory.com/265

## 5. DB server - NAT Gateway 없애고 인터넷 접속 막기

### 5-1. 현재 인터넷 접속 확인하기

```bash
root@pri-server:/# ping ietf.org
PING ietf.org (104.16.44.99) 56(84) bytes of data.
64 bytes from 104.16.44.99 (104.16.44.99): icmp_seq=1 ttl=58 time=4.72 ms
64 bytes from 104.16.44.99 (104.16.44.99): icmp_seq=2 ttl=58 time=2.48 ms
64 bytes from 104.16.44.99 (104.16.44.99): icmp_seq=3 ttl=58 time=2.54 ms
64 bytes from 104.16.44.99 (104.16.44.99): icmp_seq=4 ttl=58 time=2.52 ms
64 bytes from 104.16.44.99 (104.16.44.99): icmp_seq=5 ttl=58 time=2.60 ms
```

→ 멀쩡히 잘되는 상태… 왜냐하면 

### 5-2. NAT Gateway 생성 상태 확인하기

1. NatGateway용도로 만들어 놓은 별도의 서브넷이 있고

![스크린샷 2024-11-12 18-11-52.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65aeeff6-af9c-46de-b8cd-176592427e27/df46ba4d-8363-4fcd-ac4b-8ec89b42c239/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2024-11-12_18-11-52.png)

b. 해당 서브넷과 연결하여 NAT Gateway를 만들었으며

![스크린샷 2024-11-12 18-10-31.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65aeeff6-af9c-46de-b8cd-176592427e27/8bfd8962-220a-4d4e-853c-e1b4a0216b24/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2024-11-12_18-10-31.png)

c. public subnet처럼 인터넷 Gateway를 쓸 수 있는 라우트 테이블에 등록되어 있기 때문

![스크린샷 2024-11-12 18-12-21.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65aeeff6-af9c-46de-b8cd-176592427e27/5c9c1dbf-b8ad-4c77-9429-1ac2a0891e29/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2024-11-12_18-12-21.png)

![스크린샷 2024-11-12 18-13-53.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65aeeff6-af9c-46de-b8cd-176592427e27/3d140c6c-3ed8-44db-b780-2056de6e15d9/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2024-11-12_18-13-53.png)

### 5-3. NAT Gateway 없애기

이걸 없에서 DB용 프라이빗 서버에서는 인터넷에 접속할 수 없게 하겠음

1. PostgreSQL을 설치했으니 이제 넷에 접속할 필요가 없고
2. NAT Gateway는 비쌈..

1. private route table에서 Routes 설정 →  0.0.0.0/NATGW 삭제
    
    ![스크린샷 2024-11-12 18-28-44.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65aeeff6-af9c-46de-b8cd-176592427e27/600d75bf-12ae-404e-aed6-1ada5426baa1/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2024-11-12_18-28-44.png)
    
2. NAT Gateway를 아예 삭제
    
    ![스크린샷 2024-11-12 18-30-40.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65aeeff6-af9c-46de-b8cd-176592427e27/427db796-aed5-4049-8713-30aa0b3f3b13/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2024-11-12_18-30-40.png)
    
3. NATGateway용 Subnet 삭제 
    
    ![스크린샷 2024-11-12 18-31-36.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65aeeff6-af9c-46de-b8cd-176592427e27/67e3714a-ecfa-469a-8bf6-367be14ae6d2/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2024-11-12_18-31-36.png)
    
4. 그러면 Route Table에서도 연관 Subnet에서 빠짐 

### 5-4. 인터넷 연결 끊겼는지 확인

![스크린샷 2024-11-12 18-33-37.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65aeeff6-af9c-46de-b8cd-176592427e27/6fbd7188-2944-432a-8769-7de1489d94e5/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2024-11-12_18-33-37.png)

아직 Outbound 규칙은 고치지 않은 상황

![스크린샷 2024-11-12 18-34-57.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/65aeeff6-af9c-46de-b8cd-176592427e27/97f49ab5-5264-41cb-bc86-edb35281721a/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2024-11-12_18-34-57.png)

하지만 NAT Gateway를 없애놔서 인터넷 연결은 안된다!!

Outbound rule도 업데이트해둘까 하다가 나중에 다시 인터넷에 연결해둘 일이 있을 것 같아서 보류