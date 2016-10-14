
## **User Account**

The User Account is an object with the properties:
  - **_id** [required][generated]
  - **username** [required][unique][user-input]
  - **email** [required][unique][user-input]
  - **password** [required][user-input]
  - **findHash** [generated]

---
### Create _User_
Creates a new _User Object_ used to sign-in and affect other objects associated with that _User Object_.

  **POST request**
  ```
  #/api/setup
  ```
  - Expected _Headers_

    `null`

  - Expected _Body_

  ```json
     {
       "username": "<username>",
       "email": "<email>",
       "password": "<password>"
       }
  ```

  - Expected _Response_

    - status: `200`

    - body:
    ```json
    {}
    ```

---

### Find _User_
Finds and makes active a _User Object_ with **username**/**email** and **password**.

  ```
  #/api/login
  ```
  **GET request**
  - Expected _Headers_

    `Bearer <user-token>`

  - Expected _Body_

    `null`

  - Expected _Response_
    - status: `200`
    - body:
    ```json
    {}
    ```

---

### Update _User_
Updates current associated _User Object_ property with new property.

  - Update **email**
    ```
    #/api/:userID/updateEmail
    ```
    **PUT request**
    - Expected _Headers_

      `Bearer <user token>`

    - Expected _Body_

       ```json
       {
        "email": "<new-email>"
       }
       ```

    - Expected _Response_
      - status: `200`
      - body:
      ```json
      {}
      ```

  - Update **username**
    ```
    #/api/:userID/updateUsername
    ```
    **PUT request**
    - Expected _Headers_

      `Bearer <user-token>`

    - Expected _Body_

      ```json
      {
       "username": "<new username>"
      }
      ```

    - Expected _Response_
      - status: `200`
      - body:
        ```json
        {}
        ```

  - Update **password**
    ```
    #/api/:userID/updatePassword
    ```
    **PUT request**
    - Expected _Headers_

      `Bearer <user-token>`

    - Expected _Body_

      ```json
      {
       "password": "<new password>"
      }
      ```

    - Expected _Response_
      - status: `200`
      - body:
      ```json
      {}
      ```

---
### Destroy _User_
Deletes current associated _User Object_ and all _Objects_ associated to it (_Artist_, _Galleries_, _Listings_ and _Images_).

  ```
  #/api/:userID/deleteAccount
  ```
  **DELETE request**
  - Expected _Headers_

    `Bearer <user-token>`

  - Expected _Body_

    `null`

  - Expected _Response_
    - status: `204`
    - body:
    ```json
    null
    ```