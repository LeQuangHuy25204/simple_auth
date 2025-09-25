
# I.Basic Auth API Test

## Thông tin đăng nhập
- **Username:** `admin`
- **Password:** `12345`
- **Server:** `http://localhost:3000`

## Test Cases

### 1. Public Routes (không cần auth)
# GET / http://localhost:3000/
# Expected: "Welcome! Visit first public resource."
![API Demo](./public/img/basicauthor_firstpublic.png)

# GET /public  http://localhost:3000/public
# Expected: "Welcome! Visit second public resource."
![API Demo](./public/img/second_public.png)


### 2. Protected Route - Thành công

 # GET admin:12345 http://localhost:3000/secure
# Expected: "You have accessed a protected resource 🎉" (Status: 200)

![API Demo](./public/img/protected_thanhcong.png)

### 3. Protected Route - Thất bại

# Không có auth
# GET http://localhost:3000/secure
# Expected: "Authentication required." (Status: 401)
![API Demo](./public/img/authentication%20_required.png)

# Sai thông tin
# GET admin:1234 http://localhost:3000/secure  
# Expected: "Access denied." (Status: 403)
![API Demo](./public/img/access%20denied.png)


# II.cookie_auth api test
 Thông tin đăng nhập
- **Username:** `admin`
- **Password:** `12345`
- **Server:** `http://localhost:3001`
# tEST CASE 
# post/ http://localhost:3001/login
# Expected: "logged in"
![API Demo](./public/img/login_cookie_thanhcong.png)
# mongodb save cookie in database 
![API Demo](./public/img/mongodb_cookie_loggedin.png)

# POST http://localhost:3001/login (with pass-wrong)
# Expected: "INVALID CREDENTIAL"
![API Demo](./public/img/image_wrong_cookie.png)

# get http://localhost:3001/profile(khi login thanfh cong)
respon: Welcome user 1, your cookie is valid.
![API Demo](./public/img/xemprofile_cookie_thanhcong.png)

# post / http://localhost:3001/logout
respon:Logged out
![API Demo](./public/img/image_logout_cookie.png)
sau khi logout mongodb se xoa cookie trong database ddi
![API Demo](./public/img/saukhilogout_cookie.png)
