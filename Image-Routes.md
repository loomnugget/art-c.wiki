
## **Image**

### Adding an Image to Artist Profile
  ```
  #/api/artist/:artistID/photo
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

### Remove an Image from Artist Profile
  ```
  #/api/artist/:artistID/photo/:photoID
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

### Adding an Image to Gallery
  ```
  #/api/gallery/:galleryID/photo
  ```
  - Expected _Headers_

  - Expected _Body_

  - Expected _Response_
    - status: `200`
    - body:
    ```json
    {

    }
    ```

### Remove an Image from Gallery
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

### Adding an Image to Listing
  ```
  #/api/listing/:listingID/photo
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

### Remove an Image from Listing
  ```
  #/api/listing/:listingID/photo/:photoID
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
