## Account

### Sign Up

새로운 유저를 생성합니다.

* **URL**

  /v1/user

* **Method:**

  `POST`

* **URL Params**

  None

* **Data Params**

  `username`은 mysnu 아이디와 동일해야 합니다.

   **Required:**

   `username=[string]`
   `password=[string]`
   `password_confirmation=[string]`

   **Required:**

   `nickname=[string]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
    ```
      {
        "data": null,
        "meta": {
          "auth_token": "TOKEN"
        },
        "jsonapi": {
          "version": "1.0"
        }
      }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : "Email Invalid" }`

* **Sample Call:**

  To be added

* **Notes:**

  .

### Sign In

User credential을 전송해 API Token을 반환받습니다.

* **URL**

  /v1/user/sign_in

* **Method:**

  `POST`

* **URL Params**

  None

* **Data Params**

   **Required:**

   `username=[string]`
   `password=[string]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
    ```
      {
        "data": null,
        "meta": {
          "auth_token": "TOKEN"
        },
        "jsonapi": {
          "version": "1.0"
        }
      }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : "Email Invalid" }`

* **Sample Call:**

  To be added

* **Notes:**

  .

### Sign Out

API Token을 invalidate합니다.

* **URL**

  /v1/user/sign_out

* **Method:**

  `DELETE`

* **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 204 <br />
    **Content:**
    ```
      {
        "data": null,
        "jsonapi": {
          "version": "1.0"
        }
      }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : "Email Invalid" }`

* **Sample Call:**

  To be added

* **Notes:**

  .

### User Information

로그인된 유저의 정보를 반환합니다. API Token의 validity 체크에 이용할 수 있습니다.

* **URL**

  /v1/user

* **Method:**

  `GET`

* **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
    ```
      {
        "data": {
          "id": "1",
          "type": "users",
          "attributes": {
            "nickname": "NICKNAME",
            "username": "USERNAME",
            "created_at": "2017-12-02T17:21:56.268Z",
            "updated_at": "2017-12-02T17:21:56.576Z",
            "email": "USERNAME@snu.ac.kr",
            "is_confirmed": false
          }
        },
        "jsonapi": {
          "version": "1.0"
        }
      }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : "Email Invalid" }`

* **Sample Call:**

  To be added

* **Notes:**

  .

### Update User Information

유저의 프로필을 업데이트 합니다.

* **URL**

  /v1/user

* **Method:**

  `PUT`

* **URL Params**

  None

* **Data Params**

  `username`은 변경할 수 없습니다.

   **Optional:**

   `nickname=[string]`
   `password=[string]`
   `password_confirmation=[string]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
    ```
      {
        "data": {
          "id": "1",
          "type": "users",
          "attributes": {
            "nickname": "NICKNAME",
            "username": "USERNAME",
            "created_at": "2017-12-02T17:21:56.268Z",
            "updated_at": "2017-12-02T17:21:56.576Z",
            "email": "USERNAME@snu.ac.kr",
            "is_confirmed": false
          }
        },
        "jsonapi": {
          "version": "1.0"
        }
      }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : "Email Invalid" }`

* **Sample Call:**

  To be added

* **Notes:**

  .

### Request Email Confirmation

마이스누 인증 메일 전송을 요청합니다. 인증 메일을 재전송 할 경우에만 이용합니다.

* **URL**

  /v1/user/confirm_email

* **Method:**

  `POST`

* **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
    ```
      {
        "data": null,
        "meta": {
          "message": "인증 메일이 전송되었습니다."
        },
        "jsonapi": {
          "version": "1.0"
        }
      }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : "Email Invalid" }`

* **Sample Call:**

  To be added

* **Notes:**

  .

### Confirm email

인증 메일로 전송받은 인증 토큰을 전송해 마이스누 인증을 완료합니다.

* **URL**

  /v1/user/confirm_email

* **Method:**

  `PATCH`

* **URL Params**

   **Required:**

   `confirmation_token=[string]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
    ```
      {
        "data": null,
        "meta": {
          "message": "마이스누 계정 인증에 성공하였습니다."
        },
        "jsonapi": {
          "version": "1.0"
        }
      }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : "Email Invalid" }`

* **Sample Call:**

  To be added

* **Notes:**

  .

### Request Password Reset

비밀번호 초기화를 요청합니다.

* **URL**

  /v1/user/reset_password

* **Method:**

  `POST`

* **URL Params**

  None

* **Data Params**

   **Required:**

   `username=[string]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
    ```
      {
        "data": null,
        "meta": {
          "message": "비밀번호 초기화 메일이 마이스누 계정으로 발송되었습니다."
        },
        "jsonapi": {
          "version": "1.0"
        }
      }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : "Email Invalid" }`

* **Sample Call:**

  To be added

* **Notes:**

  .

### Reset Password

메일로 전송받은 비밀번호 초기화 토큰을 이용해 비밀번호를 수정합니다.

* **URL**

  /v1/user/reset_password

* **Method:**

  `PATCH`

* **URL Params**

  None

* **Data Params**
   **Required:**

   `reset_token=[string]`
   `password=[string]`


* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
    ```
      {
        "data": null,
        "meta": {
          "message": "비밀번호가 성공적으로 변경되었습니다."
        },
        "jsonapi": {
          "version": "1.0"
        }
      }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : "Email Invalid" }`

* **Sample Call:**

  To be added

* **Notes:**

  .
