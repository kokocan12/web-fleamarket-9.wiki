모든 route에 `api` 나 `v1`같은 prefix를 붙이기 위해서는 [Global prefix](https://docs.nestjs.com/faq/global-prefix)를 사용한다.

```javascript
const app = await NestFactory.create(AppModule);
app.setGlobalPrefix('api');
```