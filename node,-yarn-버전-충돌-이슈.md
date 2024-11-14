# node, yarn 버전 충돌

NCloud 서버(ubuntu)에서 nest 서버를 배포하기 위한 환경을 마련하던 도중 버전 충돌 이슈가 있었습니다.

우선 nodejs를 설치하는 과정입니다.

```bash
apt update
apt install nodejs
node -v
```

nodejs를 설치하고 버전을 출력해보면 12버전이 나옵니다.

![image](https://github.com/user-attachments/assets/457b8011-4393-48e7-8ab2-256f5b8c6526)

2024년 11월 14일 기준으로 버전이 22.11.0인 것을 확인하면 상당히 낮은 버전입니다.

일단 yarn을 설치합니다.

yarn을 설치하기 위해 npm을 설치해주고 yarn을 글로벌로 설치합니다.

```bash
apt install npm 
apt install -g yarn 
```

yarn 명령어를 입력했을 때 다음과 같은 오류가 뜬다면 원격 서버에 재접속 해줍니다.
![image](https://github.com/user-attachments/assets/89b7bcce-bef6-4ca0-9a5e-417a98387a8a)

이제 yarn install을 해준다면 다음과 같은 에러가 발생합니다.

![image](https://github.com/user-attachments/assets/93697181-23e1-45f1-a48f-f0f90b56a165)

노드의 버전이 16버전 이상이어야 하는데 12버전이라는 에러가 발생합니다.

nodejs를 최신 버전으로 업데이트해야 합니다.