
### **Listing**

  #### Create _Listing_
  ```
  #/api/gallery/:galleryID/listing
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

  #### Find _Listing_
  ```
  #/api/gallery/:galleryID/listing/:listingID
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

  #### Update _Listing_
  ```
  #/api/gallery/:galleryID/listing/:listingID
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

  #### Destroy _Listing_
  ```
  #/api/gallery/:galleryID/listing/:listingID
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

  #### Add _Image_ to _Listing_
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

  #### Remove _Image_ from _Listing_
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
