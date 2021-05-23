## **Get All Users**

Returns json data about all users.

- **URL**

  localhost:3000/users

- **Method:**

  `GET`

- **URL Params**

  **Required:**

  None

- **Data Params**

  None

- **Success Response:**

  - **Code:** 200 <br />
    **Content:** `[{ _id : 60a96d74d2916822287f86c7, name : "Michael Bloom" },{ id : 89a96d74d2916822287f86c9, name : "Michael Bloom" }]`

- **Error Response:**

  - **Code:** 500 INTERNAL SERVER ERROR <br />
    **Content:** 

  OR

  - **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

- **Sample Call:**

  ```javascript
  $.ajax({
    url: "/users",
    type: "GET",
    success: function (r) {
      console.log(r);
    },
  });
  ```

&nbsp;

## **Get User By ID**

---

Returns json data about a single user.

- **URL**

  localhost:3000/users/:id

- **Method:**

  `GET`

- **URL Params**

  **Required:**

  `_id=[string]`

- **Data Params**

  None

- **Success Response:**

  - **Code:** 200 <br />
    **Content:** `{ _id : 60a96d74d2916822287f86c7, name : "Michael Bloom" }`

- **Error Response:**

  - **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "User doesn't exist" }`

  OR

  - **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

- **Sample Call:**

  ```javascript
  $.ajax({
    url: "/users/60a96d74d2916822287f86c7",
    type: "GET",
    success: function (r) {
      console.log(r);
    },
  });
  ```

&nbsp;

## **Add New User / Registration**

---

Add json data about a single user.

- **URL**

  localhost:3000/users

- **Method:**

  `POST`

- **URL Params**

  **Required:**

  None

- **Data Params**

  `name=[string]`
  `password=[string]`
  `contactNo=[string]`
  `type=[string]`

- **Success Response:**

  - **Code:** 200 <br />
    **Content:** `{ _id : 60a96d74d2916822287f86c7, name : "Michael Bloom" }`

- **Error Response:**

  - **Code:** 500 INTERNAL SERVER ERROR <br />
    **Content:** `{ error : "User doesn't exist" }`

  OR

  - **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

- **Sample Call:**

  ```javascript
  $.ajax({
    url: "/users",
    dataType: "json",
    type: "POST",
    success: function (r) {
      console.log(r);
    },
  });
  ```

  &nbsp;

## **Update An Existing User**

---

Update json data about a single user.

- **URL**

  localhost:3000/users/:id

- **Method:**

  `PUT`

- **URL Params**

  **Required:**

  None

- **Data Params**

  `name=[string]`
  `password=[string]`
  `contactNo=[string]`
  `type=[string]`

- **Success Response:**

  - **Code:** 200 <br />
    **Content:**  `{ _id : 60a96d74d2916822287f86c7, name : "Michael Bloom" }`

- **Error Response:**

  - **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "User doesn't exist" }`

  OR

  - **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

- **Sample Call:**

  ```javascript
  $.ajax({
    url: "/users/60a96d74d2916822287f86c7",
    dataType: "json",
    type: "PUT",
    success: function (r) {
      console.log(r);
    },
  });
  ```

&nbsp;

## **Delete User By ID**

---

Delete json data about a single user.

- **URL**

  localhost:3000/users/:id

- **Method:**

  `DELETE`

- **URL Params**

  **Required:**

  `_id=[string]`

- **Data Params**

  None

- **Success Response:**

  - **Code:** 200 <br />
    **Content:** `{ _id : 60a96d74d2916822287f86c7, name : "Michael Bloom" }`

- **Error Response:**

  - **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "User doesn't exist" }`

  OR

  - **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

- **Sample Call:**

  ```javascript
  $.ajax({
    url: "/users/60a96d74d2916822287f86c7",
    type: "DELETE",
    success: function (r) {
      console.log(r);
    },
  });
  ```
