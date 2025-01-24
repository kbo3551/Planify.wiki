## API 명세서

### **Login API**

#### Endpoints
| **URL**                   | **Method** | **Description** |
|---------------------------|------------|-----------------|
| `/api/login/register`     | POST       | 회원가입         |
| `/api/login/`             | POST       | 로그인          |

#### 1. Register (회원가입)
- **URL**: `/api/login/register`
- **Method**: POST

##### Request Body
```json
{
  "memberId": "string",
  "password": "string",
  "nickName": "string",
  "name": "string",
  "gender": "string",
  "isAdmin": "boolean"
}
```

##### Response
```json
{
  "status": 200,
  "message": "회원가입 성공",
  "data": null
}
```

#### 2. Login (로그인)
- **URL**: `/api/login/`
- **Method**: POST

##### Request Body
```json
{
  "memberId": "string",
  "password": "string"
}
```

##### Response
```json
{
  "status": 200,
  "message": "로그인 성공",
  "data": {
    "redirectUrl": "/main"
  }
}
```

---

### **OAuth2 Login API**

#### Endpoints
| **URL**                        | **Method** | **Description**          |
|--------------------------------|------------|--------------------------|
| `/login/oauth2/code/kakao`     | GET        | Kakao OAuth2 인증 처리    |

#### 1. Kakao OAuth2 Login
- **URL**: `/login/oauth2/code/kakao`
- **Method**: GET

##### Description
> Kakao 소셜 로그인을 처리합니다.

##### Response
```json
{
  "status": 200,
  "message": "로그인 성공",
  "data": {
    "memberId": "kakao_{id}",
    "nickName": "string",
    "name": "string",
    "roles": ["ROLE_USER"]
  }
}
```

---

### **Admin Member Management API**

#### Endpoints
| **URL**                              | **Method** | **Description**    |
|--------------------------------------|------------|--------------------|
| `/admin/api/members/`                | GET        | 모든 사용자 조회    |
| `/admin/api/members/{memberNo}`      | GET        | 사용자 상세 조회    |
| `/admin/api/members/`                | POST       | 사용자 등록        |
| `/admin/api/members/{memberNo}`      | PUT        | 사용자 수정        |
| `/admin/api/members/{memberNo}`      | DELETE     | 사용자 삭제        |

#### 1. Get All Members (모든 사용자 조회)
- **URL**: `/admin/api/members/`
- **Method**: GET

##### Response
```json
{
  "status": 200,
  "message": "",
  "data": [
    {
      "memberId": "string",
      "name": "string",
      "nickName": "string",
      "isAdmin": "boolean"
    }
  ]
}
```

#### 2. Get Member Details (사용자 상세 조회)
- **URL**: `/admin/api/members/{memberNo}`
- **Method**: GET

##### Response
```json
{
  "status": 200,
  "message": "",
  "data": {
    "memberId": "string",
    "name": "string",
    "nickName": "string",
    "isAdmin": "boolean"
  }
}
```

#### 3. Create Member (사용자 등록)
- **URL**: `/admin/api/members/`
- **Method**: POST

##### Request Body
```json
{
  "memberId": "string",
  "name": "string",
  "nickName": "string",
  "password": "string",
  "isAdmin": "boolean"
}
```

##### Response
```json
{
  "status": 200,
  "message": "사용자가 등록되었습니다.",
  "data": null
}
```

#### 4. Update Member (사용자 수정)
- **URL**: `/admin/api/members/{memberNo}`
- **Method**: PUT

##### Request Body
```json
{
  "name": "string",
  "nickName": "string",
  "isAdmin": "boolean"
}
```

##### Response
```json
{
  "status": 200,
  "message": "사용자 정보가 수정되었습니다.",
  "data": null
}
```

#### 5. Delete Member (사용자 삭제)
- **URL**: `/admin/api/members/{memberNo}`
- **Method**: DELETE

##### Response
```json
{
  "status": 200,
  "message": "사용자가 삭제되었습니다.",
  "data": null
}
```

---

### **Todo API**

#### Endpoints
| **URL**                   | **Method** | **Description** |
|---------------------------|------------|-----------------|
| `/api/todos/member`       | GET        | 회원별 Todo 목록 조회 |
| `/api/todo`               | POST       | Todo 생성        |
| `/api/todos/{todoId}`     | GET        | Todo 조회        |
| `/api/todos/{todoId}`     | PUT        | Todo 수정        |
| `/api/todos/{todoId}`     | DELETE     | Todo 삭제        |

#### 1. Get Todos by Member (회원별 Todo 목록 조회)
- **URL**: `/api/todos/member`
- **Method**: GET

##### Response
```json
{
  "status": 200,
  "message": "",
  "data": [
    {
      "id": "number",
      "title": "string",
      "description": "string"
    }
  ]
}
```

#### 2. Create Todo (Todo 생성)
- **URL**: `/api/todo`
- **Method**: POST

##### Request Body
```json
{
  "title": "string",
  "description": "string"
}
```

##### Response
```json
{
  "status": 200,
  "message": "일정이 생성되었습니다.",
  "data": {
    "id": "number",
    "title": "string",
    "description": "string"
  }
}
```

#### 3. Update Todo (Todo 수정)
- **URL**: `/api/todos/{todoId}`
- **Method**: PUT

##### Request Body
```json
{
  "title": "string",
  "description": "string"
}
```

##### Response
```json
{
  "status": 200,
  "message": "일정이 수정되었습니다.",
  "data": {
    "id": "number",
    "title": "string",
    "description": "string"
  }
}
```

#### 4. Get Todo (Todo 조회)
- **URL**: `/api/todos/{todoId}`
- **Method**: GET

##### Response
```json
{
  "status": 200,
  "message": "",
  "data": {
    "id": "number",
    "title": "string",
    "description": "string"
  }
}
```

#### 5. Delete Todo (Todo 삭제)
- **URL**: `/api/todos/{todoId}`
- **Method**: DELETE

##### Response
```json
{
  "status": 200,
  "message": "일정 삭제완료",
  "data": null
}
```

---

### **Notice API**

#### Endpoints
| **URL**                   | **Method** | **Description** |
|---------------------------|------------|-----------------|
| `/api/notices`            | GET        | 공지사항 목록 조회 |
| `/api/notices/{noticeId}` | GET        | 공지사항 조회    |
| `/admin/api/notices`      | POST       | 공지사항 생성    |
| `/admin/api/notices/{noticeId}` | PUT   | 공지사항 수정    |
| `/admin/api/notices/{noticeId}` | DELETE| 공지사항 삭제    |

#### 1. Get All Notices (공지사항 목록 조회)
- **URL**: `/api/notices`
- **Method**: GET

##### Response
```json
{
  "status": 200,
  "message": "",
  "data": [
    {
      "id": "number",
      "title": "string",
      "content": "string"
    }
  ]
}
```

#### 2. Create Notice (공지사항 생성)
- **URL**: `/admin/api/notices`
- **Method**: POST

##### Request Body
```json
{
  "title": "string",
  "content": "string"
}
```

##### Response
```json
{
  "status": 200,
  "message": "공지사항이 등록되었습니다.",
  "data": {
    "id": "number",
    "title": "string",
    "content": "string"
  }
}
```

#### 3. Update Notice (공지사항 수정)
- **URL**: `/admin/api/notices/{noticeId}`
- **Method**: PUT

##### Request Body
```json
{
  "title": "string",
  "content": "string"
}
```

##### Response
```json
{
  "status": 200,
  "message": "공지사항이 수정되었습니다.",
  "data": {
    "id": "number",
    "title": "string",
    "content": "string"
  }
}
```

#### 4. Get Notice (공지사항 조회)
- **URL**: `/api/notices/{noticeId}`
- **Method**: GET

##### Response
```json
{
  "status": 200,
  "message": "",
  "data": {
    "id": "number",
    "title": "string",
    "content": "string"
  }
}
```

#### 5. Delete Notice (공지사항 삭제)
- **URL**: `/admin/api/notices/{noticeId}`
- **Method**: DELETE

##### Response
```json
{
  "status": 200,
  "message": "공지사항이 삭제되었습니다.",
  "data": null
}
```

---

### **Member API**

#### Endpoints
| **URL**                         | **Method** | **Description**      |
|---------------------------------|------------|----------------------|
| `/api/member/profile`           | GET        | 사용자 프로필 조회     |
| `/api/member/profile/update`    | PUT        | 사용자 프로필 수정     |

#### 1. Get Profile (사용자 프로필 조회)
- **URL**: `/api/member/profile`
- **Method**: GET

##### Response
```json
{
  "status": 200,
  "message": "",
  "data": {
    "memberId": "string",
    "name": "string",
    "nickName": "string",
    "isAdmin": "boolean"
  }
}
```

#### 2. Update Profile (사용자 프로필 수정)
- **URL**: `/api/member/profile/update`
- **Method**: PUT

##### Request Body
```json
{
  "name": "string",
  "nickName": "string"
}
```

##### Response
```json
{
  "status": 200,
  "message": "정보가 수정되었습니다.",
  "data": null
}
```

