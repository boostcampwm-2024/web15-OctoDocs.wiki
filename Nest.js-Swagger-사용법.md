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

