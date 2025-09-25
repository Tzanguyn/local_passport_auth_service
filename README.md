# Local Passport Auth Service - Postman Testing Guide

Dự án này sử dụng **Passport.js Local Strategy** để xác thực người dùng với Express Session. Đây là một authentication service hoàn chỉnh với hash password và session management.

## 📁 Cấu trúc Project

```
local_passport_auth_service/
├── app.js              # Main application
├── package.json        # Dependencies
├── config/
│   └── passport.js     # Passport Local Strategy configuration
├── models/
│   └── User.js         # User model with bcrypt hashing
└── routes/
    └── auth.js         # Authentication routes
```

## 🚀 Khởi chạy Server

```bash
cd src/local_passport_auth_service
npm install
node app.js
```

**Server chạy tại:** `http://localhost:3000`
**Database:** MongoDB tại `mongodb://127.0.0.1:27017/passport_local_demo`

## 📋 API Endpoints

| Method | Endpoint | Mô tả | Authentication |
|--------|----------|-------|----------------|
| POST | `/auth/register` | Đăng ký người dùng mới | ❌ Không cần |
| POST | `/auth/login` | Đăng nhập với Passport | ❌ Username/Password |
| GET | `/auth/logout` | Đăng xuất | ✅ Session required |
| GET | `/auth/profile` | Xem thông tin profile | ✅ Session required |

---

## 🧪 Postman Test Cases

### 1. 📝 Register (Đăng ký người dùng)

**Request Configuration:**
- **Method:** `POST`
- **URL:** `http://localhost:3000/auth/register`
- **Body (raw JSON):**
  ```json
  {
    "username": "testuser",
    "password": "testpassword123"
  }
  ```

**Expected Response (200 OK):**
```json
{
  "message": "User registered successfully"
}
```
![alt text](public/images/image.png)

**Error Response (400 Bad Request):**
```json
{
  "error": "E11000 duplicate key error collection: passport_local_demo.users index: username_1 dup key: { username: \"testuser\" }"
}
```
![alt text](public/images/image-1.png)
---

### 2. 🔐 Login (Đăng nhập với Passport)

**Request Configuration:**
- **Method:** `POST`
- **URL:** `http://localhost:3000/auth/login`
- **Body (raw JSON):**
  ```json
  {
    "username": "testuser",
    "password": "testpassword123"
  }
  ```

**Expected Response (200 OK):**
```json
{
    "message": "Logged in successfully",
    "user": {
        "_id": "68d540f7701e449f278dfcc8",
        "username": "testuser",
        "password": "$2b$10$PvR4LS4qT5nr8kjtSUCQ0e59T.MnZimBfcsRKL2NAxOyimRPP9K.W",
        "__v": 0
    }
}
```
![alt text](public/images/image-2.png)

## In MongoDB
![alt text](public/images/image-5.png)
**⚠️ Quan trọng:** 
- Passport sẽ tự động tạo session cookie
- Cookie `connect.sid` sẽ được set trong browser/Postman
- Session được manage bởi express-session

**Error Response (401 Unauthorized):**
```json
{
  "message": "Unauthorized"
}
```
*(Passport trả về 401 khi login thất bại)*

![alt text](public/images/image-3.png)
---

### 3. 👤 Profile (Protected Route)

**Request Configuration:**
- **Method:** `GET`
- **URL:** `http://localhost:3000/auth/profile`

**Expected Response (200 OK) - Khi đã login:**
```json
{
    "message": "Logged in successfully",
    "user": {
        "_id": "68d540f7701e449f278dfcc8",
        "username": "testuser",
        "password": "$2b$10$PvR4LS4qT5nr8kjtSUCQ0e59T.MnZimBfcsRKL2NAxOyimRPP9K.W",
        "__v": 0
    }
}
```
![alt text](public/images/image-4.png)
**Error Response (401 Unauthorized) - Khi chưa login:**
```json
{
  "message": "Not authenticated"
}
```
![alt text](public/images/image-7.png)
---

### 4. 🚪 Logout (Đăng xuất)

**Request Configuration:**
- **Method:** `GET`
- **URL:** `http://localhost:3000/auth/logout`

**Expected Response (200 OK):**
```json
{
  "message": "Logged out"
}
```
![alt text](public/images/image-6.png)
**Sau khi logout:**
- Session sẽ bị destroy
- Cookie vẫn có thể tồn tại nhưng session data đã bị xóa
- Truy cập profile sẽ trả về "Not authenticated"

---

## 🔄 Complete Test Flow

### Scenario 1: Happy Path (Flow thành công)
```
1. Register → User được tạo
2. Login → Session được tạo, cookie set
3. Profile → Hiển thị thông tin user
4. Logout → Session destroyed
5. Profile → "Not authenticated"
```

### Scenario 2: Error Handling
```
1. Register duplicate username → Error 400
2. Login với sai password → Error 401
3. Access Profile without login → Error 401
4. Logout without login → Success (graceful handling)
```

---

## 🔧 Postman Configuration Tips

### 1. Environment Variables
```
passport_base_url = http://localhost:3000
```

### 2. Collection Structure
```
📁 Local Passport Auth Service
  ├── 📄 1. Register User
  ├── 📄 2. Login (Success)
  ├── 📄 3. Profile (After Login)
  ├── 📄 4. Logout
  ├── 📄 5. Profile (After Logout)
  ├── 📄 6. Login (Wrong Password)
  ├── 📄 7. Register (Duplicate User)
  └── 📄 8. Profile (No Session)
```



## 📊 Expected Results Matrix

| Action | Status | Cookie Status | Profile Access | Notes |
|--------|--------|---------------|----------------|-------|
| Register | 200 | No cookie | ❌ Unauthorized | User created in DB |
| Login (Valid) | 200 | Cookie set | ✅ Authorized | Session active |
| Login (Invalid) | 401 | No cookie | ❌ Unauthorized | Passport blocks request |
| Profile (With Session) | 200 | Cookie exists | ✅ Show user data | Session valid |
| Profile (No Session) | 401 | No/invalid cookie | ❌ Not authenticated | Need to login |
| Logout | 200 | Cookie cleared | ❌ Not authenticated | Session destroyed |

---

## 🔐 Security Features

### Password Hashing
- Sử dụng **bcryptjs** với salt rounds = 10
- Password được hash trước khi lưu vào database
- Method `isValidPassword()` để compare passwords

### Session Management
- Express-session với secret key
- Session data stored server-side
- Cookie chỉ chứa session ID

### Passport.js Features
- **Local Strategy** cho username/password authentication
- **Serialize/Deserialize** user cho session
- **isAuthenticated()** middleware để protect routes

---

## 🐛 Troubleshooting

### Issue 1: MongoDB Connection Error
**Error:** `MongoNetworkError: connect ECONNREFUSED`
**Solution:**
```bash
# Start MongoDB service
net start MongoDB
# Or using mongod
mongod --dbpath="C:\data\db"
```

### Issue 2: "Cannot find module" errors
**Solution:**
```bash
cd src/local_passport_auth_service
npm install
```

### Issue 3: Login returns 401 but credentials are correct
**Possible causes:**
- MongoDB không chạy
- User chưa được tạo (run register trước)
- Password hash không match
- Passport strategy configuration lỗi

**Debug steps:**
1. Check MongoDB connection
2. Verify user exists in database
3. Test password hashing manually

### Issue 4: Session không persist
**Possible causes:**
- Cookie settings không đúng
- Session secret không được set
- MongoDB session store không hoạt động

**Solution:**
- Verify session configuration trong `app.js`
- Check Postman cookie settings
- Ensure MongoDB connection

### Issue 5: Profile route returns "Not authenticated" sau khi login
**Possible causes:**
- Cookie không được gửi trong request
- Session expired
- Passport deserialize function lỗi

**Solution:**
- Check cookie trong Postman
- Verify session trong MongoDB
- Test immediately after login

---

## 🔍 Advanced Testing

### Test Session Persistence
1. Login successfully
2. Restart Postman (giữ cookies)
3. Test profile route → Should still work
4. Clear cookies manually
5. Test profile route → Should fail

### Test Password Security
```javascript
// Pre-request script to generate strong password
const chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@#$%^&*";
let password = "";
for (let i = 0; i < 12; i++) {
    password += chars.charAt(Math.floor(Math.random() * chars.length));
}
pm.globals.set("strong_password", password);
```

### Test Concurrent Sessions
1. Login với user A trong Collection A
2. Login với user B trong Collection B  
3. Both should have separate sessions
4. Profile requests should return respective user data

---

## 📝 Notes

- **Session Storage:** Default memory store (production cần Redis/MongoDB store)
- **Password Policy:** Không có validation (có thể thêm middleware)
- **Rate Limiting:** Không có protection against brute force
- **CSRF Protection:** Không được implement (cần thêm cho production)
- **Cookie Security:** HttpOnly và Secure flags nên được set cho production

---

