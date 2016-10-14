
## **Artist Profile**

The Artist Profile is an object with the properties:
  - **_id** [required][generated]
  - **userID** [required][generated]
  - **galleries** [generated]
  - **photoID** [generated]
  - **username** [required][generated]
  - **created** [required][generated]
  - **firstname** [required][user-input][min-length 3]
  - **lastname** [required][user-input][min-length 3]
  - **city** [required]
  - **zip** [required]
  - **about**
  - **phone** [unique]

---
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
---

### Find _Artist_
Finds _Artist Object_ using specified **artistID**.

  ```
  #/api/login
  ```
  **GET request**
  - Expected _Headers_

    `Bearer <user-token>`

  - Expected _Body_

    `null`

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

---

### Update _Artist_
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

---    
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

### Add _Image_ to _Artist_
Creates new _Image Object_ and attaches reference to associated _Artist Object_.

  ```
  #/api/artist/:artistID/photo
  ```
  - Expected _Headers_

  `Bearer <user-token>`

  - Expected _Body_

  - Expected _Response_
    - status: `200`
    - body:
    ```json
    {
 
    }
    ```

### Remove _Image_ from _Artist_
Destroys _Image Object_ and removes reference from associated _Artist Object_.

  ```
  #/api/artist/:artistID/photo/:photoID
  ```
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