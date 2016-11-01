
Updates current associated _User Object_ username with new input.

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
