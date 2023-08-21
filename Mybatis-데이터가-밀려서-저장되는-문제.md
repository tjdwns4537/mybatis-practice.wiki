### 문제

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