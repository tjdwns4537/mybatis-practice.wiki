### Swagger 설정 코드

<br/>

```
implementation group: 'io.springfox', name: 'springfox-swagger2', version: '3.0.0'
implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:2.0.2'
```

- springboot/swagger version 호환성을 맞춰야함

<br/>

```
@EnableSwagger2
public class SwaggerConfig {

    @Bean
    public Docket api() {
        return new Docket(DocumentationType.OAS_30) // 3.0 문서버전으로 세팅
                .apiInfo(apiInfo())
                .select()
                .apis(RequestHandlerSelectors.basePackage("com.mybatistest.member.controller"))
                .paths(PathSelectors.any())
                .build();
    }

    private ApiInfo apiInfo() {
        return new ApiInfoBuilder()
                .title("Swagger 3.0 Api Sample")
                .description("This is Sample")
                .version("1.0")
                .build();
    }
}

```

<br/>

### 코드 설명

- @EnableSwagger2: 스웨거 활성화
- Docket: Swagger 설정을 도와주는 클래스
- groupName(): Docker Bean 충돌 방지를 위함
- consume(), produces()는 각각 Request Content-Type, Response Content-Type에 대한 설정 (선택)
- apiInfo(): Swagger API문서에 대한 설명을 표기 (선택)
- select(): ApiSelectorBuilder를 생성해 apis()와 paths()를 사용할 수 있게 해줌
- apis(): Swagger API문서로 만들기 원하는 Base Package 경로 (필수)
- path(): URL경로를 지정해 해당 URL에 해당하는 요청만 Swagger API 문서로 만듬 (필수)
- useDefaultResponseMessages(): false로 설정하면 swagger에서 제공해주는 응답코드에 대한 기본 메시지를 제거해줌 (200,401,403,404)


<br/>

### Swagger 사용하기
- localhost/swagger-ui.html](http://localhost:8080/swagger-ui/index.html) 경로를 통해 Swagger API 문서 페이지를 볼 수 있음