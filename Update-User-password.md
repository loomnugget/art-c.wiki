
Updates current associated _User Object_ password with new input.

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
