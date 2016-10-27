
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