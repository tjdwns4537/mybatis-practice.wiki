- WHERE ~ AND 문을 쓰는게 아닌 아래 코드를 이용하면 좋습니다.

```
<select id="findByIdAndPassword" resultType="kia.com.mybatistest.model.dto.JoinUserDto">
        
        SELECT * FROM users

        <where>
            <if test="userEmail != null">AND user_email = #{userEmail}</if>
            <if test="userPassword != null">AND user_password = #{userPassword}</if>
        </where>
</select>
```