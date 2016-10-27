
### Create _Artist_
Creates new _Artist Object_ with data from associated _User Object_.

  ```
  #/api/artist/:artistID
  ```
  **POST request**
  - Expected _Headers_

    `Bearer <user-token>`

  - Expected _Body_

    ```json
    {
      "firstname": "<first-name>",
      "lastname": "<last-name>",
      "city": "<city>",
      "zip": "<zipcode>",
      "about": "<about-artist>",
      "phone": "<phone-number>"
    }
    ```

  - Expected _Response_
    - status: `200`
    - body:
    ```json
    {
      "_id": "<generated-id>",
      "firstname": "<first-name>",
      "lastname": "<last-name>",
      "city": "<city>",
      "zip": "<zipcode>",
      "about": "<about-artist>",
      "phone": "<phone-number>",
      "userID": "<pulled-user-id>",
      "username": "<pulled-username>",
      "email": "<pulled-email>",
      "__v": "0",
      "galleries": "[]<empty-galleries-array>",
      "created": "<generated-date>",
    }
    ```
