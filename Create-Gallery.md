
  ```
  #/api/artist/:artistID/gallery
  ```
  - Expected _Headers_

    `Bearer <user-token>`

  - Expected _Body_

  ```json
    {
      "name": "<gallery-name>",
      "desc": "<description>",
      "category": "<category>"
    }
    ```

  - Expected _Response_
    - status: `200`
    - body:
    ```json
    {
      "__v": "0",
      "name": "<gallery-name>",
      "desc": "<description>",
      "username": "<pulled-username>",
      "category": "<category>",
      "created": "<date>",
      "userID": "<pulled-userID>",
      "artistID": "<pulled-artistID>",
      "listings": "[]<array-for-listings>",
      "photoID": "<space-for-photoID>"
    }
    ```
