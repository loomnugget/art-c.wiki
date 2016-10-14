
## **Gallery**

The Gallery is an object with the properties:
  - **_id** [required][generated]
  - **userID** [required][generated]
  - **artistID** [required][generated]
  - **listings** [generated]
  - **photoID** [generated]
  - **username** [required][unique][user-input]
  - **created** [required][generated]
  - **category** [required][input]
  - **name** [required][input]
  - **desc** [required][input]

### Create _Gallery_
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

### Find _Gallery_
  ```
  #/api/artist/:artistID/gallery/:galleryID
  ```
  - Expected _Headers_

   `Bearer <user-token>`

  - Expected _Body_

    ```json

    ```

  - Expected _Response_
    - status: `200`
    - body:
    ```json
    {

    }
    ```

### Updating _Gallery_
  ```
  #/api/artist/:artistID/gallery/:galleryID
  ```
  - Expected _Headers_

   `Bearer <user-token>`

  - Expected _Body_

    ```json

    ```

  - Expected _Response_
    - status: `200`
    - body:
    ```json
    {

    }
    ```

### Destroy _Gallery_
  ```
  #/api/artist/:artistID/gallery/:galleryID
  ```
  - Expected _Headers_

   `Bearer <user-token>`

  - Expected _Body_

    ```json

    ```

  - Expected _Response_
    - status: `204`
    - body:
    ```json
    {}
    ```

### Add _Image_ to _Gallery_
  ```
  #/api/gallery/:galleryID/photo
  ```
  - Expected _Headers_

   `Bearer <user-token>`

  - Expected _Body_

    ```json

    ```

  - Expected _Response_
    - status: `200`
    - body:
    ```json
    {

    }
    ```

### Remove _Image_ from _Gallery_
  ```
  #/api/gallery/:galleryID/photo/:photoID
  ```
  - Expected _Headers_

   `Bearer <user-token>`

  - Expected _Body_

    ```json

    ```

  - Expected _Response_
    - status: `204`
    - body:
    ```json
    {}
    ```