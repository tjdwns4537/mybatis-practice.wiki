### 문제1.

- 데이터베이스에서 데이터 조회할 때는 정상적으로 조회가 됨. 그런데, postman으로 전체 데이터 조회를 해보면 컬럼이 한 칸씩 밀려서 조회됨을 볼 수 있음

<br/>

### 해결 방법

- mapper.xml 에서 객체에 대한 멤버를 제대로 조회하지 못해 발생하는 문제
- 쿼리 대상 타입을 resultType으로 지정하는 방법말고, resultMap으로 특정 type을 직접 정의하고 resultMap으로 조회하는 방법

<br/>

#### 코드

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="kia.com.mybatistest.model.dao.UserMapper">

    <resultMap id="UserDto" type="kia.com.mybatistest.model.dto.JoinUserDto">
        <result property="userId" column="user_id"/>
        <result property="userName" column="user_name"/>
        <result property="userEmail" column="user_email"/>
        <result property="userPassword" column="user_password"/>
    </resultMap>

    <select id="getAllUserDataList" resultMap="UserDto">
        SELECT * FROM users;
    </select>

    <select id="saveUser" resultMap="UserDto">
        INSERT INTO users(user_name, user_email, user_password) VALUES (#{userName}, #{userEmail}, #{userPassword});
    </select>
</mapper>

```


### 문제2.

- 데이터 타입을 TIMESTAMP로 저장하기 위해서는 DATE_FORMAT 함수가 필요합니다. 이를 사용하지 않는다면 이전 컬럼을 가리키며 잘못된 데이터를 넣는다는 예외가 나와 정확한 예외 처리가 어렵습니다.

<br/>

### 해결 방법

- INSERT문에서 DATE_FORMAT(#{멤버명},'날짜형태(%Y-%m ~~)') 를 사용
- 멤버 변수는 String으로 선언

```
- Dto
@Getter
@Setter
public class JoinUserDto {
    private int userId;
    private String userName;
    private String userEmail;
    private String userPassword;
//    @DateTimeFormat(pattern = "yyyy-MM-dd'T'HH:mm:ss")
    private String createAt;
//    @DateTimeFormat(pattern = "yyyy-MM-dd'T'HH:mm:ss")
    private String modifyAt;

    public JoinUserDto(String userName, String userEmail, String userPassword, String createAt, String modifyAt) {
        this.userName = userName;
        this.userEmail = userEmail;
        this.userPassword = userPassword;
        this.createAt = createAt;
        this.modifyAt = modifyAt;
    }
}

- Mapper.xml

<mapper>
    <select id="saveUser" resultMap="UserDto">
        INSERT INTO users(user_name, user_email, user_password, create_at, modify_at)
        VALUES (#{userName},
                #{userEmail},
                #{userPassword},
                DATE_FORMAT(#{createAt}, '%Y-%m-%d %H:%i:%s'),
                now()
                );
    </select>
</mapper>
```