### 도메인 ( Table과 Dto의 각 필드값이 동일 )

- Users / UserDto

```

@Getter
@Setter
public class UserDto {

    private Long userId;
    private String userName;
    private String userPhoneNumber;
}

```


- Orders / OrderDto

```

@Getter
@Setter
public class OrderDto {
    private Long orderId;
    private String orderNumber;

    @JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "yyyy-MM-dd HH:mm:ss")
    @DateTimeFormat(pattern = "yyyy-MM-dd HH:mm:ss")
    private LocalDateTime orderCreateAt;

    private UserDto userDto;
}

```


### OrderMapper.xml

```

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">

<mapper namespace="com.example.thinkorder.repo.mapper.OrderMapper">

    <resultMap id="UserDto" type="com.example.thinkorder.model.UserDto">
        <result property="userId" column="user_id"/>
        <result property="userName" column="user_name"/>
        <result property="userPhoneNumber" column="user_phone_number"/>
    </resultMap>

    <resultMap id="OrderDto" type="com.example.thinkorder.model.OrderDto">
        <result property="orderId" column="order_id"/>
        <result property="orderNumber" column="order_number"/>
        <result property="orderCreateAt" column="order_create_at"/>
        <association property="userDto" column="user_id" resultMap="UserDto"/>
    </resultMap>

    <select id="findAll" resultMap="OrderDto">
        SELECT *
        FROM orders o
                 JOIN users u
                      ON o.user_id = u.user_id;
    </select>

    <insert id="save" keyProperty="orderId" useGeneratedKeys="true" parameterType="OrderDto">
        INSERT INTO orders(order_number, order_create_at, user_id)
        VALUES (#{orderNumber}, #{orderCreateAt}, #{userId});
    </insert>
</mapper>

```

- 요점.
1. association 의 property : 필드명, column : 테이블 컬럼명, , resultMap : 반환 타입
2. query: SELECT 선택 컬럼 FROM 선택 테이블 JOIN 부모 테이블 ON 자식 테이블 컬럼과 부모 테이블의 컬럼에 대한 조건
3. Orders TABLE 의 조인 컬럼은 user_id INT FOREIGN KEY 를 가지고 있다.