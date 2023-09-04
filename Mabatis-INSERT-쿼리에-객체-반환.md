### INSERT 쿼리

```

    <resultMap id="UserDto" type="kia.com.mybatistest.model.dto.UserDto">
        <result property="userId" column="user_id"/>
        <result property="userName" column="user_name"/>
        <result property="userEmail" column="user_email"/>
        <result property="userPassword" column="user_password"/>
        <result property="createAt" column="create_at"/>
        <result property="modifyAt" column="modify_at"/>
    </resultMap>

    <insert id="saveUser" parameterType="UserDto" useGeneratedKeys="true" keyProperty="userId">
        INSERT INTO users(user_name, user_email, user_password, create_at, modify_at)
        VALUES (#{userName},
                #{userEmail},
                #{userPassword},
                DATE_FORMAT(#{createAt}, '%Y-%m-%d %H:%i:%s'),
                now()
               );

        <selectKey keyProperty="userId" order="AFTER" resultType="UserDto">
            SELECT LAST_INSERT_ID() AS userId;
        </selectKey>
    </insert>

```

- INSERT 쿼리만 넣는다면 void로 반환합니다.
- selectKey로 INSERT 후 LAST_INSERT_ID 메소드로 마지막 ID값을 자동으로 설정해줍니다.


### save 메소드

```

    public Optional<UserDto> saveUser(UserDto userDto) {
        userMapper.saveUser(userDto); 
        // 데이터베이스에 저장하고 생성된 기본 키 값을 userDto에 설정해줄 것입니다.

        return Optional.of(userDto);
        // Id값이 설정된 userDto를 반환
    }

```
- 쿼리가 정상 동작하고 있음이 확인되므로, 굳이 findById해서 다시 db에서 조회해서 가져오는 것이 아닌 saveUser에 사용된 피라미터를 그대로 반환해준다.

