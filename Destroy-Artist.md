
### Destroy _Artist_

  ```
  #/api/artist/:artistID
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
    {}
    ```
