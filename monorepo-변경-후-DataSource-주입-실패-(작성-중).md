# monorepo 변경 후 DataSource 주입 실패 해결 과정

### 이슈 
[이슈 #185](https://github.com/boostcampwm-2024/web15-OctoDocs/issues/185)

현재 저희 프로젝트에서는 typeORM을 사용하여 데이터베이스에 접근하고 있습니다.

그리고 Repository 계층을 커스텀하기 위해 다음과 같이 Repository를 extends하여 사용 중입니다.

```ts
import { DataSource, Repository } from 'typeorm';
import { Node } from './node.entity';
import { Injectable } from '@nestjs/common';

@Injectable()
export class NodeRepository extends Repository<Node> {
  constructor(private dataSource: DataSource) {
    super(Node, dataSource.createEntityManager());
  }

  async findById(id: number): Promise<Node | null> {
    return await this.findOneBy({ id });
  }
}

```
그리고 기존 구조에서 turbo를 사용하여 monorepo 구조로 변경하였습니다.

변경한 이후 각 workspace(frontend, backend) 별로 node_modules가 존재하고 root에도 node_modules가 존재합니다.

그런데 이렇게 monorepo 구조로 변경한 뒤 DataSource가 주입되지 않는 이슈가 발생했습니다.

이 이슈의 원인을 파악하기 위해서 @nestjs/typeorm과 typeorm의 차이점에 대해 알아야 합니다.

## @nestjs/typeorm과 typeorm의 차이점

TypeORM은 Node.js용 객체 관계형 매핑(ORM) 패키지이고 엔티티와 테이블 간 매핑을 담당합니다.

@nestjs/typeorm은 nest.js의 DI 컨테이너와 호환되도록 typeorm의 인스턴스를 관리합니다.

@nestjs/typeorm은 typeorm에 의존하기 때문에 nest.js에서 typeorm을 사용하려면 두 패키지를 함께 설치해야 합니다.

```bash
yarn add @nestjs/typeorm typeorm
```

## DataSource 주입받는 과정

DataSource를 주입받기 위해서 TypeOrmModule의 forRoot 메소드를 통해 데이터베이스에 대한 설정을 해야 합니다.

```ts

import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';

@Module({
  imports: [
    TypeOrmModule.forRoot({
      type: 'mysql',
      host: 'localhost',
      port: 3306,
      username: 'root',
      password: 'root',
      database: 'test',
      entities: [],
      synchronize: true,
    }),
  ],
})
export class AppModule {}

```
다음은 공식 문서의 forRoot 메소드에 대한 설명입니다.

**The forRoot() method supports all the configuration properties exposed by the DataSource constructor from the [TypeORM](https://typeorm.io/data-source-options#common-data-source-options) package. In addition, there are several extra configuration properties described below.**

위 설명을 통해 @nestjs/typeorm 패키지는 typeorm 패키지에 의존하는 것을 알 수 있습니다.

위 설정이 끝난다면 프로젝트 내 모든 곳에서 typeorm의 DataSource와 EntityManager를 주입받을 수 있습니다.

그리고 Repository를 사용하기 위해서 해당 모듈에서 forFeature를 사용하여 어떠한 엔티티에 대한 레포지토리를 사용할 지 알려줘야 합니다.

```ts

import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { UsersService } from './users.service';
import { UsersController } from './users.controller';
import { User } from './user.entity';

@Module({
  imports: [TypeOrmModule.forFeature([User])],
  providers: [UsersService],
  controllers: [UsersController],
})
export class UsersModule {}

```

위 설정을 마쳤다면 Repository를 커스텀 할 수 있습니다.

현재 저희 프로젝트에서 사용하는 엔티티는 Node, Page, Edge가 있고 모두 Repository를 커스텀해서 사용 중입니다.

아래는 저희 프로젝트에서 사용하는 NodeRepository입니다.

```ts
import { DataSource, Repository } from 'typeorm';
import { Node } from './node.entity';
import { Injectable } from '@nestjs/common';

@Injectable()
export class NodeRepository extends Repository<Node> {
  constructor(private dataSource: DataSource) {
    super(Node, dataSource.createEntityManager());
  }

  async findById(id: number): Promise<Node | null> {
    return await this.findOneBy({ id });
  }
}

```

설정을 모두 마쳤다면 DataSource는 의존성 주입이 성공적으로 이루어져야 합니다.

실제로 위 코드에서 DataSource는 의존성 주입이 잘 되었으나 monorepo로 변경한 다음 의존성 주입이 이루어지지 않았습니다.

workspace가 생기면서 의존성에 문제가 생긴 것으로 추측하였고 정확한 원인 파악을 위해 monorepo의 hoisting에 대해 알아야 합니다.

### monorepo hoisting

package.json에 workspace를 정의하여 apps 디렉토리 내부의 모든 디렉토리는 workspace로 인식합니다.

```json
{ ...
  "workspaces": [
    "apps/*"
  ],
  ...
}
```

저희 프로젝트에서는 apps라는 디렉토리 내부에 backend와 frontend workspace를 생성했고 각 workspace 내부에는 package.json이 존재합니다.

<img src="https://github.com/user-attachments/assets/c5cf910f-fd9a-4bc9-96ef-db61e5fe5c76" width="300" />


이 상태에서 backend 디렉토리에 typeorm을 설치해보겠습니다.

```bash
yarn add typeorm
```
<img src="https://github.com/user-attachments/assets/4c0423a3-86de-4acf-aaa1-20cc356c82f4" width="500" />

typeorm을 backend 디렉토리에서 생성했지만 backend 디렉토리 내부의 node_modules에 존재하지 않고 루트 디렉토리 내부의 node_modules에 존재하는 것을 확인할 수 있습니다.

이렇게 monorepo를 구성할 때 종속성이 루트 디렉토리에 설치되는 것을 hoisting이라고 합니다.

그렇다면 backend 디렉토리에서는 어떻게 루트 디렉토리에 있는 패키지를 사용할 수 있을까요?

<img src="https://github.com/user-attachments/assets/898debd8-af22-4ed5-ac2c-400543b67ec8" width="500" />


node.js에서는 module을 import 할 때 현재 디렉토리부터 부모 디렉토리를 거쳐 루트 디렉토리까지 모든 node_modules를 확인합니다.

즉 backend 디렉토리 내부의 node_modules에는 패키지가 존재하지 않지만 루트 디렉토리의 node_modules에는 패키지가 존재하기 때문에 해당 패키지를 import 할 수 있습니다.

그렇다면 backend 디렉토리 내부에서 이미 설치한 패키지와 다른 버전의 패키지를 동일하게 설치한다면 어떻게 될까요?

typeorm 1.0.0 버전을 설치하고 typeorm 2.0.0 버전을 설치한다면 어떻게 될까요?

node.js가 패키지를 import 하는 과정을 생각해보면 쉽게 이해할 수 있습니다.

<img src="https://github.com/user-attachments/assets/8c3434c2-8dfa-49b5-8548-5cc8cbed207f" width="500" />

typeorm 1.0.0 버전은 hoisting이 발생하여 루트 디렉토리 내부에 설치되고 typeorm 2.0.0 버전은 backend 디렉토리 내부에 설치됩니다.

backend 디렉토리는 가장 가까운 node_modules를 참고하기 때문에 2.0.0 버전을 import 하고 다른 workspace에서는 루트 디렉토리의 1.0.0 버전을 import 하게 됩니다.

그렇다면 지금까지 학습한 내용을 정리해보겠습니다. 

1. @nestjs/typeorm은 typeorm을 import 하여 DataSource를 의존성 주입할 수 있게 도와준다. 
2. monorepo에서 의존성을 설치하면 hoisting이 발생하여 루트 디렉토리에 생성된다.
3. 이미 생성된 패키지의 다른 버전을 생성하면 해당 workspace 디렉토리 내부에 생성된다.

### 이슈 원인

monorepo 구조로 변경한 뒤 DataSource 주입이 되지 않았던 이유는 서로 다른 버전의 typeorm이 루트 디렉토리와 backend 디렉토리 내부에 존재했기 때문입니다.

그런데 @nestjs/typeorm의 경우 오직 루트 디렉토리에만 존재했습니다.

<img src="https://github.com/user-attachments/assets/558e13a6-5ecc-4944-bbd5-a703cc7d4eb3" width="500" />


@nestjs/typeorm은 내부적으로 typeorm을 import 하여 사용합니다.

즉 @nestjs/typeorm 패키지를 사용하여 데이터베이스 설정을 했을 때 @nestjs/typeorm은 가장 가까운 루트 디렉토리의 typeorm의 DataSource를 생성하여 DI 컨테이너에 등록합니다.

DataSource를 성공적으로 주입하기 위해서는 루트 디렉토리 typeorm의 DataSource를 사용해야 합니다.

하지만 backend 디렉토리에서 typeorm을 import 할 경우 루트 디렉토리가 아닌 가장 가까운 backend 디렉토리에 설치된 DataSource를 가져옵니다.

루트 디렉토리 DataSource와 백엔드 디렉토리 DataSource는 분명히 다른 클래스이기 때문에 주입에 실패하는 현상이 발생한 것이었습니다.

이제 다시 node repository 코드를 봅시다.

**apps/backend/src/node/node.repository.ts**
```ts
import { DataSource, Repository } from 'typeorm';
import { Node } from './node.entity';
import { Injectable } from '@nestjs/common';

@Injectable()
export class NodeRepository extends Repository<Node> {
  constructor(private dataSource: DataSource) {
    super(Node, dataSource.createEntityManager());
  }

  async findById(id: number): Promise<Node | null> {
    return await this.findOneBy({ id });
  }
}

```

위에서 DataSource는 백엔드 디렉토리 내부 node_modules의 typeorm에서 가져온 것이지만 DI 컨테이너에 등록된 DataSource는 루트 디렉토리 내부 node_modules의 typeorm에서 가져온 것이기 때문에 주입에 실패합니다.

<img src="https://github.com/user-attachments/assets/40b9c864-4158-45d4-b782-8287bf52db0f" width="1000" />

### 해결 방안 

해결 방안은 간단합니다. 

@nestjs/typeorm이 사용하는 typeorm과 백엔드 디렉토리에서 사용하는 typeorm을 같은 것을 사용하면 됩니다.

첫 번째 시도한 방법입니다.

nest.js에게 의존성 주입을 맡기지 않고 DataSource를 주입합니다.

```ts
import { DataSource, Repository } from 'typeorm';
import { Node } from './node.entity';
import { Injectable } from '@nestjs/common';
import { InjectDataSource } from '@nestjs/typeorm';

@Injectable()
export class NodeRepository extends Repository<Node> {
  constructor(@InjectDataSource() private dataSource: DataSource) {
    super(Node, dataSource.createEntityManager());
  }

  async findById(id: number): Promise<Node | null> {
    return await this.findOneBy({ id });
  }
}

@nestjs/typeorm에서 InjectDataSource를 통해 DataSource를 주입하면 이 DataSource는 자연스럽게 @nestjs/typeorm이 존재하는 위치의 node_modules부터 탐색하기 때문에 같은 DataSource를 사용하게 됩니다.

```

하지만 이는 임시방편이고 근본적인 해결책은 아닙니다.

근본적으로 해결하기 위해서는 @nestjs/typeorm과 backend 디렉토리가 사용하는 typeorm을 통일시켜야 합니다.

처음에는 루트 package.json과 backend package.json에 버전이 다른 typeorm이 설치되었을 것이라고 생각했습니다.

하지만 오직 backend package.json에만 typeorm이 존재했습니다.

혹시나 해서 yarn이 아닌 npm으로 설치했더니 이번에는 중복 설치가 발생하지 않고 루트 디렉토리에만 typeorm이 설치가 되어 DataSource가 정상적으로 주입되었습니다.


# 참고 
https://toss.tech/article/node-modules-and-yarn-berry
https://toss.tech/article/lightning-talks-package-manager
https://medium.com/@designdevelop/yarn-workspaces-%EB%AA%A8%EB%85%B8%EB%A0%88%ED%8F%AC-%EB%8F%84%EC%9E%85%EA%B8%B0-c0310ca41c0e
https://docs.nestjs.com/techniques/database
https://classic.yarnpkg.com/blog/2018/02/15/nohoist/

