
Updates current associated _User Object_ email with new input.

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
