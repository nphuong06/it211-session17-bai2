# Phần 1: Phân tích logic lỗi xác thực JWT trong JwtAuthenticationFilter

## Nguyên nhân lỗi

Lỗi xảy ra do sự không nhất quán giữa `JwtAuthenticationFilter` và `JwtTokenProvider` trong quá trình xác thực JWT.

Trong đoạn mã hiện tại:

```java
if(StringUtils.hasText(jwt) &&tokenProvider.

validateToken(jwt, null)){
```

phương thức `validateToken()` được gọi với tham số thứ hai là `null`.

Tuy nhiên, theo cách triển khai chuẩn của `JwtTokenProvider` trong Lesson 3, phương thức này thường có dạng:

```java
public boolean validateToken(String token, UserDetails userDetails)
```

và thực hiện kiểm tra:

```java
String username = extractUsername(token);

return username.

equals(userDetails.getUsername())
        &&!

isTokenExpired(token);
```

## Điểm không nhất quán

`JwtAuthenticationFilter` truyền giá trị `null` thay cho đối tượng `UserDetails`:

```java
tokenProvider.validateToken(jwt, null)
```

Trong khi đó, `JwtTokenProvider` cần một đối tượng `UserDetails` hợp lệ để:

- So sánh username trong JWT với username của người dùng.
- Kiểm tra token có thuộc về người dùng hiện tại hay không.
- Kiểm tra thời gian hết hạn của token.

Khi `userDetails` bằng `null`, hệ thống sẽ gặp một trong hai trường hợp:

### Trường hợp 1: Ném NullPointerException

```java
userDetails.getUsername()
```

sẽ gây ra lỗi vì `userDetails` không tồn tại.

### Trường hợp 2: validateToken trả về false

Nếu phương thức được xử lý ngoại lệ nội bộ, việc thiếu `UserDetails` sẽ khiến quá trình xác thực thất bại và trả về
`false`.

## Hậu quả

Điều kiện sau luôn thất bại:

```java
if(StringUtils.hasText(jwt) &&tokenProvider.

validateToken(jwt, null))
```

Do đó đoạn mã bên dưới sẽ không được thực thi:

```java
String username = tokenProvider.getUsernameFromJWT(jwt);

UserDetails userDetails =
        userDetailsService.loadUserByUsername(username);
```

Đồng thời hệ thống cũng không tạo và lưu Authentication vào SecurityContext:

```java
SecurityContextHolder.getContext()
```

Kết quả là Spring Security không nhận diện được người dùng đã đăng nhập và trả về:

```text
403 Forbidden
```

hoặc coi request là chưa được xác thực.

## Kết luận

Nguyên nhân chính là `JwtAuthenticationFilter` gọi:

```java
tokenProvider.validateToken(jwt, null)
```

trong khi `JwtTokenProvider` yêu cầu một đối tượng `UserDetails` hợp lệ để thực hiện xác thực. Cần tải `UserDetails` từ
username trong JWT trước, sau đó truyền đối tượng này vào `validateToken()`. Chỉ khi token hợp lệ mới thiết lập
`Authentication` vào `SecurityContextHolder`.