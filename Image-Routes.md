
## **Image**

### Add Image to Artist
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

### Remove Image from Artist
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

### Add Image to Gallery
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

### Remove Image from Gallery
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

### Add Image to Listing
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

### Remove Image from Listing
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
