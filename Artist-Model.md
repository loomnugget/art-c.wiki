The Model properties can have various conditions which determine how the user interacts with them:
  - **[required]** | this property, if left off, will cause the object to not be created or affected.
  - **[unique]** | this property cannot match the same property of another, similar object.
  - **[input]** | this property is user-created.
  - **[generated]** | this property is created automatically, either by being generated when the object is created or pulled from another associated object.
  - **[validated]** | this property can be selected from a pre-made, validated list of options.
  - **[min-length #]** | this property has a minimum input-length of "#".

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