# Yorkie란?
Yorkie는 Google Docs 및 Figma와 같은 실시간 협업 애플리케이션을 구축하기 위한 도구 모음을 제공하는 오픈 소스 문서 저장소입니다.

실시간 동시 편집이 가능하도록 내부적으로 CRDT 알고리즘을 사용합니다.

# Novel Editor란?
아래 학습 정리를 참고해주시길 바랍니다.
https://github.com/boostcampwm-2024/web15-OctoDocs/wiki/Novel%EC%9D%B4%EB%9E%80%3F

AutoMerge나 Yjs와 같은 다른 라이브러리와 달리 Yorkie에는 SDK, 클라우드 또는 자체 호스팅 서버가 포함된 풀스택 솔루션이 포함되어 있어 애플리케이션에서 공동 편집 기능을 구현하기가 더 쉽습니다.

# Yorkie 사용법
Yorkie를 사용하는 방법은 크게 두 가지가 있습니다.

Yorkie에서 제공해주는 서버를 사용하는 방식과 자체적으로 띄운 서버에서 사용하는 방식이 있습니다.

Yorkie에서 제공해주는 서버를 사용하기 위해서는 아래 링크에서 API Key를 발급받아야 합니다.
https://yorkie.dev/dashboard/login

Yorkie 클라이언트를 생성할 때 주소는 **https://api.yorkie.dev**로 하고 발급받은** APIKey**를 사용하면 됩니다.
```js
async function main() {
  // 01. create a new client instance and connect to the yorkie server.
  const client = new yorkie.Client('https://api.yorkie.dev', {
    apiKey: 'xxxxxxxxxxxxxxxxxxxx',
  });
  await client.activate();
  // ...
}
```

만약 자체적으로 띄운 서버를 사용하고 싶다면 yorkie cli를 설치하여 사용할 수 있습니다.

CLI 설치 방법
https://yorkie.dev/docs/cli

아니면 docker를 통해 간단하게 yorkie 서버를 띄울 수 있습니다.

```bash
docker run -p 8080:8080 yorkieteam/yorkie server
```

자체적으로 서버를 띄웠다면 서버 url을 통해 yorkie를 연동할 수 있습니다.

```js
async function main() {
  // 01. create a new client instance and connect to the yorkie server.
  const client = new yorkie.Client('localhost:8080');
  await client.activate();
  // ...
}
```

# Novel과 Yorkie 연동
우선 yorkie를 설치합니다.

```bash
yarn add yorkie
```

# 출처
https://yorkie.dev/docs
https://github.com/boostcampwm-2024/web15-OctoDocs/wiki/Novel%EC%9D%B4%EB%9E%80%3F