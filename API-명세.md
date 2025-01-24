<html>
<body>
<html><head></head><body><h1>API 명</h1>
<h2>목록</h2>
<ul>
<li><a href="https://chatgpt.com/c/67933055-4860-800e-b533-4881729413da#login-api">Login API</a></li>
<li><a href="https://chatgpt.com/c/67933055-4860-800e-b533-4881729413da#oauth2-login-api">OAuth2 Login API</a></li>
<li><a href="https://chatgpt.com/c/67933055-4860-800e-b533-4881729413da#admin-member-management-api">Admin Member Management API</a></li>
</ul>
<hr>
<h2>Login API</h2>
<h3>Endpoints</h3>

URL | Method | Description
-- | -- | --
/api/login/register | POST | 회원가입
/api/login/ | POST | 로그인


<h4>1. Get All Members (모든 사용자 조회)</h4>
<ul>
<li><strong>URL</strong>: <code inline="">/admin/api/members/</code></li>
<li><strong>Method</strong>: GET</li>
</ul>
<h5>Response</h5>
<pre><code class="language-json">{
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
</code></pre>
<h4>2. Get Member Details (사용자 상세 조회)</h4>
<ul>
<li><strong>URL</strong>: <code inline="">/admin/api/members/{memberNo}</code></li>
<li><strong>Method</strong>: GET</li>
</ul>
<h5>Response</h5>
<pre><code class="language-json">{
  "status": 200,
  "message": "",
  "data": {
    "memberId": "string",
    "name": "string",
    "nickName": "string",
    "isAdmin": "boolean"
  }
}
</code></pre>
<h4>3. Create Member (사용자 등록)</h4>
<ul>
<li><strong>URL</strong>: <code inline="">/admin/api/members/</code></li>
<li><strong>Method</strong>: POST</li>
</ul>
<h5>Request Body</h5>
<pre><code class="language-json">{
  "memberId": "string",
  "name": "string",
  "nickName": "string",
  "password": "string",
  "isAdmin": "boolean"
}
</code></pre>
<h5>Response</h5>
<pre><code class="language-json">{
  "status": 200,
  "message": "사용자가 등록되었습니다.",
  "data": null
}
</code></pre>
<h4>4. Update Member (사용자 수정)</h4>
<ul>
<li><strong>URL</strong>: <code inline="">/admin/api/members/{memberNo}</code></li>
<li><strong>Method</strong>: PUT</li>
</ul>
<h5>Request Body</h5>
<pre><code class="language-json">{
  "name": "string",
  "nickName": "string",
  "isAdmin": "boolean"
}
</code></pre>
<h5>Response</h5>
<pre><code class="language-json">{
  "status": 200,
  "message": "사용자 정보가 수정되었습니다.",
  "data": null
}
</code></pre>
<h4>5. Delete Member (사용자 삭제)</h4>
<ul>
<li><strong>URL</strong>: <code inline="">/admin/api/members/{memberNo}</code></li>
<li><strong>Method</strong>: DELETE</li>
</ul>
<h5>Response</h5>
<pre><code class="language-json">{
  "status": 200,
  "message": "사용자가 삭제되었습니다.",
  "data": null
}
</code></pre>
<hr>
<p>(기존 문서 내용 계속 유지됨...)</p></body></html><!--EndFragment-->
</body>
</html># API Specifications

## 목록
- [[Login API](https://chatgpt.com/c/67933055-4860-800e-b533-4881729413da#login-api)](#login-api)
- [[OAuth2 Login API](https://chatgpt.com/c/67933055-4860-800e-b533-4881729413da#oauth2-login-api)](#oauth2-login-api)
- [[Admin Member Management API](https://chatgpt.com/c/67933055-4860-800e-b533-4881729413da#admin-member-management-api)](#admin-member-management-api)

---

## Login API

### Endpoints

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

## OAuth2 Login API

### Endpoints

| **URL**                        | **Method** | **Description**          |
|--------------------------------|------------|--------------------------|
| `/login/oauth2/code/kakao`     | GET        | Kakao OAuth2 인증 처리    |

#### 1. Kakao OAuth2 Login
- **URL**: `/login/oauth2/code/kakao`
- **Method**: GET

##### Description
> Kakao 소셜 로그인을 처리합니다. 사용자 정보를 바탕으로 신규 사용자를 생성하거나, 기존 사용자 정보를 업데이트합니다.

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

## Admin Member Management API

### Endpoints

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

