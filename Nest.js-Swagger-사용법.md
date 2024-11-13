# Nest.js 설치 및 설정

@nestjs/swagger를 설치합니다.

```bash
yarn add @nestjs/swagger
```

main.ts에 swagger를 적용합니다.

```ts
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';
import { SwaggerModule, DocumentBuilder } from '@nestjs/swagger';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  const config = new DocumentBuilder()
    .setTitle('OctoDocs')
    .setDescription('OctoDocs API 명세서')
    .build();
  const documentFactory = () => SwaggerModule.createDocument(app, config);
  SwaggerModule.setup('api', app, documentFactory);
  await app.listen(3000);
}
bootstrap();
```

@ApiOperation 데코레이터를 사용하면 각 api 별로 설명을 쓸 수 있습니다.

```ts
  @ApiOperation({ summary: '페이지를 생성하고 노드도 생성합니다.' })
  @Post('/')
  @HttpCode(HttpStatus.CREATED)
  async createPage(@Body() body: CreatePageDto): Promise<{ message: string }> {
    await this.pageService.createPage(body);
    return {
      message: PageResponseMessage.PAGE_CREATED,
    };
  }
```
![image](https://github.com/user-attachments/assets/72c23326-3339-4bea-8119-a6d7b70428c9)


다음은 request API를 표현하는 방법입니다.

dto를 사용한다면 먼저 dto의 각 필드에 대한 설명을 @ApiProperty 데코레이터를 사용하여 작성할 수 있습니다.

```ts
import { ApiProperty } from '@nestjs/swagger';
import { IsString, IsNumber, IsJSON } from 'class-validator';

export class CreatePageDto {
  @ApiProperty({
    example: 'nest.js 사용법',
    description: '페이지 제목입니다.',
  })
  @IsString()
  title: string;

  @ApiProperty({
    example: 'nest를 설치합니다.',
    description: '페이지 내용입니다.',
  })
  @IsJSON()
  content: JSON;

  @ApiProperty({
    example: '14',
    description: 'x 좌표입니다.',
  })
  @IsNumber()
  x: number;

  @ApiProperty({
    example: '14',
    description: 'y 좌표입니다.',
  })
  @IsNumber()
  y: number;
}

```

그 다음 컨트롤러에서 @ApiBody 데코레이터를 사용하여 dto를 넣어줍니다.

```ts
  @ApiOperation({ summary: '페이지를 생성하고 노드도 생성합니다.' })
  @ApiBody({
    description: 'post',
    type: CreatePageDto,
  })
  @Post('/')
  @HttpCode(HttpStatus.CREATED)
  async createPage(@Body() body: CreatePageDto): Promise<{ message: string }> {
    await this.pageService.createPage(body);
    return {
      message: PageResponseMessage.PAGE_CREATED,
    };
  }
```
![image](https://github.com/user-attachments/assets/44b49935-a7ba-4449-b677-1e161dcd4211)

다음은 ResponseApi를 사용하는 방법입니다.

마찬가지로 dto의 각 필드에 대한 설명을 쓴 다음
@ApiResponse 데코레이터의 type으로 넣어주면 됩니다.

```ts
  @ApiResponse({
    type: FindNodesResponseDto,
  })
  @ApiOperation({
    summary:
      '모든 노드 정보를 가져옵니다. (페이지 정보 중 id와 title만 가져옵니다.)',
  })
  @Get('/')
  @HttpCode(HttpStatus.OK)
  async getNodes() {
    const nodes = await this.nodeService.findNodes();
    return {
      message: NodeResponseMessage.NODE_ALL_RETURNED,
      nodes: nodes,
    };
  }
```

# Swagger 문서 사용법

만약 localhost의 3000번 포트에서 nest 서버를 띄웠다면 /api 경로로 접근하면 됩니다.

http://localhost:3000/api

![image](https://github.com/user-attachments/assets/84e07e4d-ec97-40b4-a76a-cabfedb820e1)

다양한 api들을 볼 수 있고 원하는 api를 클릭합니다.

클릭하면 request와 response에 대한 상세 정보를 확인할 수 있습니다.

![image](https://github.com/user-attachments/assets/91b13dd0-f735-4893-a718-8ff4c24fc6fc)

try it out을 클릭하면 직접 요청을 날려볼 수 있습니다.

![image](https://github.com/user-attachments/assets/72a45de2-8559-4499-ac67-5c70d58ce858)

요청에 대한 default 값이 들어있는 모습을 확인할 수 있고 자유롭게 수정할 수 있습니다.

자유롭게 수정한 후 요청을 날리면 응답 값을 확인할 수 있습니다.

![image](https://github.com/user-attachments/assets/c6cfa17c-3249-443e-94e4-2a547d208c99)
