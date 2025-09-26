npm install 
-Khởi chạy server App : node app.js

ĐĂNG KÝ trường hợp thành công
Method: POST
URL: http://localhost:3000/auth/register
Body (raw JSON): 
{
  "username": "admin",
  "password": "12345"
}
Kết quả: "message": "User registered successfully!"
![alt text](public/image/1.png)
Check in Database
![alt text](public/image/2.png)

============================================
ĐĂNG KÝ trường hợp không thành công
Method: POST
URL: http://localhost:3000/auth/register
Body (raw JSON): 
{
  "username": "admin",
  "password": "12345"
}
Kết quả: 
{
    "error": "User registration failed",
    "details": "E11000 duplicate key error collection: sessionAuth.users index: username_1 dup key: { username: \"admin\" }"
}
![alt text](public/image/5.png)

==============================================
ĐĂNG NHẬP (LOGIN) trường hợp thành công
Method: POST
URL: http://localhost:3000/auth/login
Body (raw JSON): 
{
  "username": "admin",
  "password": "12345"
}
Kết quả: "message": "Login successful!"
![alt text](public/image/3.png)
![alt text](public/image/7.png)
Check in Database
![alt text](public/image/4.png)


=============================================
ĐĂNG NHẬP (LOGIN) trường hợp không thành công
Method: POST
URL: http://localhost:3000/auth/login
Body (raw JSON): 
{
  "username": "adminn",
  "password": "12345"
}
Kết quả: "error": "Invalid username or password"
![alt text](public/image/6.png)

==============================================
TRUY CẬP PROFILE 
Method: GET
URL: http://localhost:3000/auth/profile
Kết quả: 
{
    "_id": "68d6c1861c0bdfc699bf3532",
    "username": "admin",
    "__v": 0
}
![alt text](public/image/8.png)

==================================================
ĐĂNG XUẤT (LOGOUT)
Method: GET
URL: http://localhost:3000/auth/logout
Kết quả: "message": "Logout successful!"
![alt text](public/image/9.png)
Check in database
![alt text](public/image/10.png)

===================================================
TRUY CẬP PROFILE sau khi đã logout
Method: GET
URL: http://localhost:3000/auth/profile
Kết quả:  "error": "Unauthorized"
![alt text](public/image/11.png)

==================================================