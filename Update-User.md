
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
