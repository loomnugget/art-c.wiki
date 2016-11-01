
# **Models**
---

The Models for our _User Objects_ are:
  - **_User_**  
    - Account that allows individuals to **GET** other Artists' Profiles, Galleries and Listings.
  - **_Artist_**
    - Profile that allows users to **POST**, **PUT** and **DELETE** Galleries, Listings and Images associated with that Artist.
    - Can have an attached _Profile Image_
  - **_Gallery_**
    - Object that contains currently available _Listings_.
    - Can have an attached _Gallery Image_.
  - **_Listing_**
    - Object that shows a currently listed item.
    - Can have an attached _Listing Image_.
  - **_Image_**
    - Object that contains an image along with image properties.
    - Can be attached to _Artist_, _Gallery_ or _Listing_.

---

The Model properties can have various conditions which determine how the user interacts with them:
  - **[required]** | this property, if left off, will cause the object to not be created or affected.
  - **[unique]** | this property cannot match the same property of another, similar object.
  - **[input]** | this property is user-created.
  - **[generated]** | this property is created automatically, either by being generated when the object is created or pulled from another associated object.
  - **[validated]** | this property can be selected from a pre-made, validated list of options.
  - **[min-length #]** | this property has a minimum input-length of "#".

---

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

---

