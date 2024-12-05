
![Sprint 34 (1)](https://github.com/user-attachments/assets/6a489b5b-0367-48bc-abfa-ecf416259ff7)

## 🍻 팀원 소개


| [J032_김동준](https://github.com/djk01281) | [J075_김현준](https://github.com/Tolerblanc) | [J097_민서진](https://github.com/summersummerwhy) | [J162_유성민](https://github.com/ezcolin2) | [J248_진예원](https://github.com/yewonJin) |
|:----------------------------------------:|:------------------------------------------:|:------------------------------------------------:|:----------------------------------------:|:----------------------------------------:|
| <img width="204" alt="스크린샷 2024-10-29 오후 11 40 13" src="https://github.com/user-attachments/assets/96e153b5-7254-4354-b17f-7436eb2a5734"> | <img width="204" alt="스크린샷 2024-10-29 오후 11 41 04" src="https://github.com/user-attachments/assets/e093f852-a6ea-4937-b0ce-b89276bd7135"> | <img width="204" alt="스크린샷 2024-10-29 오후 11 41 55" src="https://github.com/user-attachments/assets/0f638ba9-a1ad-47b8-a874-957c0119384c"> | <img width="204" alt="스크린샷 2024-10-29 오후 11 41 00" src="https://github.com/user-attachments/assets/1d77b650-70f1-4dee-9489-dc0122b7c9ff"> | <img width="204" alt="스크린샷 2024-10-29 오후 11 40 31" src="https://github.com/user-attachments/assets/db99b6b2-ae06-4758-8687-17ebb860a52b"> |
|                   INFJ                   |                   INFJ                   |                   INTP                   |                   INFP                   |                   ISTJ                   |
|      **`FE`**      |      **`BE`**      |      **`BE`**      |      **`BE`**      |      **`FE`**      |

## ⚙️ 기술 스택

<table>
    <thead>
        <tr>
            <th>Category</th>
            <th>Stack</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>
                <p align=center>Common</p>
            </td>
            <td>
                <img src="https://img.shields.io/badge/Node.js-114411?logo=node.js">
                <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=ffffff">
                <img src="https://img.shields.io/badge/Socket.io-010101?logo=Socket.io">
                <img src="https://img.shields.io/badge/YJS-05A2BA?logo=yjs&logoColor=ffffff">
                <img src="https://img.shields.io/badge/Prettier-F7B93E?logo=prettier&logoColor=ffffff">
                <img src="https://img.shields.io/badge/ESLint-4B32C3?logo=Eslint">
                <img src="https://img.shields.io/badge/yarn-2C8EBB?logo=yarn&logoColor=ffffff">
                <img src="https://img.shields.io/badge/.ENV-ECD53F?logo=.ENV&logoColor=ffffff">
            </td>
        </tr>
        <tr>
            <td>
                  <p align=center>Frontend</p>
            </td>
            <td>
                <img src="https://img.shields.io/badge/Vite-646CFF?logo=Vite&logoColor=ffffff">
                <img src="https://img.shields.io/badge/React-61DAFB?logo=React&logoColor=ffffff">
                <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=ffffff">
                <img src="https://img.shields.io/badge/React_Query-FF4154?logo=reactquery&logoColor=ffffff">
                <img src="https://img.shields.io/badge/Zustand-443E38?logo=react&logoColor=ffffff">
                <img src="https://img.shields.io/badge/Novel-3C3C3C?logo=novel&logoColor=ffffff">
                <img src="https://img.shields.io/badge/React_Flow-0078D7?logo=reactflow&logoColor=ffffff">
            </td>
        </tr>
        <tr>
            <td>
                <p align=center>Backend</p>
            </td>
            <td>
                <img src="https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=ffffff">
                <img src="https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=ffffff">
                <img src="https://img.shields.io/badge/TypeORM-FDF24A?logo=typeorm&logoColor=ffffff">
                <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=ffffff">
            </td>
        </tr>
        <tr>
            <td>
                <p align=center>Deployment</p>
            </td>
            <td>
                <img src="https://img.shields.io/badge/nginx-014532?logo=Nginx&logoColor=009639&">
                <img src="https://img.shields.io/badge/Naver Cloud Platform-03C75A?logo=naver&logoColor=ffffff">  
                <img src="https://img.shields.io/badge/GitHub Actions-2088FF?logo=GitHub Actions&logoColor=ffffff">
                <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=ffffff">
            </td>
        </tr>
        <tr>
            <td>
                <p align=center>Collaboration</p>
            </td>
            <td>
                <img src="https://img.shields.io/badge/Notion-000000?logo=Notion">
                <img src="https://img.shields.io/badge/Figma-F24E1E?logo=Figma&logoColor=ffffff">
                <img src="https://img.shields.io/badge/Slack-4A154B?logo=Slack&logoColor=ffffff">
                <img src="https://img.shields.io/badge/Gather.town-008B8B?logo=gather&logoColor=ffffff">
            </td>
        </tr>
    </tbody>
</table>


## 🔍 Sequence Diagram 

```mermaid
sequenceDiagram
    participant Subscriber as 구독자
    participant OctoDocs as OctoDocs 워크스페이스
    participant Yjs as yjs 라이브러리
    participant YSocket as y-socketIO provider
    participant WS_Server as websocket server (ysocketio)
    participant PageModule as page 모듈 (node 모듈)
    participant Redis as redis
    participant Postgres as postgres
    %% 웹소켓 연결 플로우
    note over Subscriber, YSocket: [웹소켓 연결 플로우]
    Subscriber->>OctoDocs: Y.Doc 생성 요청
    OctoDocs->>Yjs: Y.Doc 생성 수행
    Yjs->>YSocket: Y.Doc 공유 요청
    alt [Y.Doc이 존재하지 않을 때]
        YSocket->>WS_Server: 웹소켓 연결
        WS_Server->>PageModule: 데이터 조회 요청
        PageModule->>Redis: 데이터 조회 요청
        Redis->>PageModule: 데이터 조회 응답
        PageModule->>WS_Server: 데이터 조회 응답
        WS_Server->>YSocket: Y.Doc에 초기 데이터 셋팅
        YSocket->>Yjs: 웹소켓 연결 완료
    else [Y.Doc이 존재할 때]
        YSocket->>WS_Server: 웹소켓 연결
        YSocket->>Yjs: 웹소켓 연결 완료
    end
    %% 페이지 정보 변경 플로우
    note over OctoDocs, WS_Server: [페이지 정보 변경 플로우]
    OctoDocs->>Yjs: Y.Doc 데이터 변경
    Yjs->>YSocket: 변경된 데이터 전달
    YSocket->>WS_Server: 소켓 요청
    WS_Server->>PageModule: 소켓 요청
    PageModule->>Redis: 변경 사항 저장
    Redis->>PageModule: 변경 사항 저장 알림
    PageModule-->>WS_Server: 저장 완료 알림
    WS_Server-->>YSocket: 변경된 데이터 전달
    YSocket-->>Yjs: 모든 참여자들에게 Y.Doc 데이터 변경
    %% 데이터베이스 영속화 플로우
    note over Redis, Postgres: [데이터베이스 영속화 플로우]
    loop [스케줄러]
        Redis->>Postgres: 변경 사항 저장
        Postgres->>Redis: 변경 사항 저장 알림
    end
```





