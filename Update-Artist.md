
Finds _Artist Object_ with authorized user's **artistID** and updates object properties from request _Body_.

  ```
  #/api/artist/:artistID
  ```
  **PUT request**
  - Expected _Headers_

    `Bearer <user-token>`

  - Expected _Body_

    ```json
    {
      "firstname": "<new-first-name>",
      "lastname": "<new-last-name>",
      "city": "<new-city>",
      "zip": "<new-zipcode>",
      "about": "<new-about-artist>",
      "phone": "<new-phone-number>"
    }
    ```

  - Expected _Response_
    - status: `200`
    - body:
    ```json
    {
      "_id": "<generated-id>",
      "firstname": "<new-first-name>",
      "lastname": "<new-last-name>",
      "city": "<new-city>",
      "zip": "<new-zipcode>",
      "about": "<new-about-artist>",
      "phone": "<new-phone-number>",
      "userID": "<pulled-user-id>",
      "username": "<pulled-username>",
      "email": "<pulled-email>",
      "__v": "0",
      "galleries": "[]<empty-array-for-galleries>",
      "created": "<generated-date>",
    }
    ```
