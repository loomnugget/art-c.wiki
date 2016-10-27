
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
