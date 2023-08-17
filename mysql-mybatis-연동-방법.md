### mysql 연동 후 mysql setting 을 datasource bean을 통해 의존성을 주입

```

@Configuration
public class DataSourceConfig {

    @Value("${spring.datasource.username}")
    private String mysqlUserName;

    @Value("${spring.datasource.password}")
    private String mysqlPassword;

    @Value("${spring.datasource.driver-class-name}")
    private String mysqlDriverName;

    @Value("${spring.datasource.url}")
    private String mysqlUrl;

    @Bean
    public DataSource dataSource() {
        return DataSourceBuilder
                .create()
                .username(mysqlUserName)
                .password(mysqlPassword)
                .url(mysqlUrl)
                .driverClassName(mysqlDriverName)
                .build();
    }
}


```

<br/>


### 등록된 bean을 활용해 sqlSessionFactory 구성

```
@Configuration
@MapperScan("kia.com.mybatistest.dao")
public class MySQLConfig {


    @Bean
    public SqlSessionFactory sqlSessionFactory(DataSource dataSource) throws Exception {
        final SqlSessionFactoryBean sessionFactory = new SqlSessionFactoryBean();
        sessionFactory.setDataSource(dataSource);

        PathMatchingResourcePatternResolver resolver = new PathMatchingResourcePatternResolver();
        sessionFactory.setMapperLocations(resolver.getResources("classpath:mappers/*.xml"));

        Resource myBatisConfig = new PathMatchingResourcePatternResolver().getResource("classpath:mybatis-config.xml");
        sessionFactory.setConfigLocation(myBatisConfig);

        return sessionFactory.getObject();
    }
}

```


- @MapperScan: 연결할 DAO 인터페이스를 담은 패키지를 등록한다.
- SqlSessionFactory: MySql과 MyBatis를 연결해주는 객체
- SqlSessionFactoryBean: SqlSessionFactory를 생성해주는 클래스
- setDataSource(): 앞서 정의한 datasource를 참조하게 한다.
- PathMatchingResourcePatternResolver: resource 위치 검색을 돕는 Spring class
    - getResources() 로 경로 검색을 해 SqlSessionFactory에 mapper 와 mybatis-config를 set해준다.
- classpath: resource 폴더를 나타냄

<br/>

### mybatis xml setting

```

<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration PUBLIC "-//mybatis.org//DTD Config 3.0//EN" "http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
    <settings>
        <setting name="mapUnderscoreToCamelCase" value="true" />
        <setting name="callSettersOnNulls" value="true"/>
    </settings>
</configuration>

```

<br/>

### write mybatis sql query

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="kia.com.mybatistest.member.domain.userDao">
    <select id="getUserData" resultType="kia.com.mybatistest.member.domain.userDto">
        select
            title,
            name
        from
            DB_TEST
    </select>
</mapper>
```

