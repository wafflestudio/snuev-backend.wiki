## Evaluation

Evaluation 관련 API는 mysnu 인증 후에 호출 가능.

### List

강의에 달린 강의평을 조회합니다.

* **URL**

  /v1/lectures/:lecture_id/evaluations

* **Method:**

  `GET`

* **URL Params**

   **Optional:**

   `page=[integer]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
    ```
      {
        "data": [
          {
            "id": "1",
            "type": "evaluations",
            "attributes": {
              "comment": "best lecture",
              "score": 8,
              "easiness": 4,
              "grading": 3,
              "created_at": "2018-02-04T09:09:54.704Z",
              "updated_at": "2018-02-04T09:09:54.704Z",
              "can_update": true,
              "can_destroy": true
            }
          }
        ],
        "jsonapi": {
          "version": "1.0"
        }
      }
    ```

* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

* **Sample Call:**

  To be added

* **Notes:**

  .

### Create

User credential을 전송해 API Token을 반환받습니다.

* **URL**

  /v1/user/sign_in

* **Method:**

  `POST`

* **URL Params**

  None

* **Data Params**

  * `comment`는 10자 이상
  * `score`, `grading`, `easiness`는 0 ~ 10의 정수

   **Required:**

   `comment=[string]`
   `score=[integer]`
   `grading=[integer]`
   `easiness=[integer]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
    ```
      {
        "data": {
          "id": "1",
          "type": "evaluations",
          "attributes": {
            "comment": "best lecture",
            "score": 5,
            "easiness": 4,
            "grading": 3,
            "created_at": "2018-02-04T09:09:54.704Z",
            "updated_at": "2018-02-04T09:09:54.704Z",
            "can_update": true,
            "can_destroy": true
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

### Update

작성한 강의평을 수정합니다. 본인이 작성한 강의평만 수정할 수 있으며, 수정이 가능한 경우 `can_update` 필드가 `true`로 표시됩니다.

* **URL**

  /v1/lectures/:lecture_id/evaluations/:id

* **Method:**

  `PUT`

* **URL Params**

  None

* **Data Params**

  * `comment`는 10자 이상
  * `score`, `grading`, `easiness`는 0 ~ 10의 정수

   **Required:**

   `comment=[string]`
   `score=[integer]`
   `grading=[integer]`
   `easiness=[integer]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
    ```
      {
        "data": {
          "id": "1",
          "type": "evaluations",
          "attributes": {
            "comment": "best lecture",
            "score": 5,
            "easiness": 4,
            "grading": 3,
            "created_at": "2018-02-04T09:09:54.704Z",
            "updated_at": "2018-02-04T09:09:54.704Z",
            "can_update": true,
            "can_destroy": true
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

### Delete

작성한 강의평을 삭제합니다. 본인이 작성한 강의평만 삭제할 수 있으며, 수정이 가능한 경우 `can_destroy` 필드가 `true`로 표시됩니다.

* **URL**

  /v1/lectures/:lecture_id/evaluations/:id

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

* **Sample Call:**

  To be added

* **Notes:**

  .
