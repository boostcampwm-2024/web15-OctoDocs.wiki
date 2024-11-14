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

