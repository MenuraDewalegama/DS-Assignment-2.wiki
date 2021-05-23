## **Get All Products**

Returns json data about all products.

- **URL**

  localhost:3000/products

- **Method:**

  `GET`

- **URL Params**

  **Required:**

  None

- **Data Params**

  None

- **Success Response:**

  - **Code:** 200 <br />
    **Content:** `[{ _id : "60a96d74d2916822287f86c7", name : "iPhone 8", description : "Brand new condition" unitPrice : "56000"  , handOnQuantity : "50" , imagePath : "/assets/products/60a96d74d2916822287f86c7.jpeg" },{ _id : "89a96d74d2916822287f86c8", name : "iPhone 9", description : "Brand new condition" unitPrice : "78000"  , handOnQuantity : "50" , imagePath : "/assets/products/89a96d74d2916822287f86c8.jpeg" }]`

- **Error Response:**

  - **Code:** 500 INTERNAL SERVER ERROR <br />
    **Content:**

  OR

  - **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Protected resource, use Authorization header to get access." }`

- **Sample Call:**

  ```javascript
  $.ajax({
    url: "/products",
    dataType: "json",
    type: "GET",
    success: function (r) {
      console.log(r);
    },
  });
  ```

&nbsp;

## **Get Product By ID**

---

Returns json data about a single product.

- **URL**

  localhost:3000/products/:id

- **Method:**

  `GET`

- **URL Params**

  **Required:**

  `id=[string]`

- **Data Params**

  None

- **Success Response:**

  - **Code:** 200 <br />
    **Content:** `{  _id : "60a96d74d2916822287f86c7", name : "iPhone 8", description : "Brand new condition" unitPrice : "56000"  , handOnQuantity : "50" , imagePath : "/assets/products/60a96d74d2916822287f86c7.jpeg" }`

- **Error Response:**

  - **Code:** 404 NOT FOUND <br />
    **Content:** `{  error : "Product doesn't exist" }`

  OR

  - **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Protected resource, use Authorization header to get access." }`

- **Sample Call:**

  ```javascript
  $.ajax({
    url: "/products/60a96d74d2916822287f86c7",
    dataType: "json",
    type: "GET",
    success: function (r) {
      console.log(r);
    },
  });
  ```

&nbsp;

## **Add New Product **

---

Add json data about a single product.

- **URL**

  localhost:3000/products:

- **Method:**

  `POST`

- **URL Params**

  **Required:**

  None

- **Data Params**

  `name=[string]`
  `description=[string]`
  `unitPrice=[desimal]`
  `handOnQuantity=[integer]`
  `handOnQuantity=[string]`

- **Success Response:**

  - **Code:** 200 <br />
    **Content:** `{  _id : "60a96d74d2916822287f86c7", name : "iPhone 8", description : "Brand new condition" unitPrice : "56000"  , handOnQuantity : "50" , imagePath : "/assets/products/60a96d74d2916822287f86c7.jpeg"  }`

- **Error Response:**

  - **Code:** 500 INTERNAL SERVER ERROR <br />
    **Content:** 

  OR

  - **Code:** 401 UNAUTHORIZED <br />
    **Content:**  `{ error : "Protected resource, use Authorization header to get access." }`

- **Sample Call:**

  ```javascript
  $.ajax({
    url: "/products",
    dataType: "json",
    type: "POST",
    success: function (r) {
      console.log(r);
    },
  });
  ```

  &nbsp;

## **Update An Existing Product**

---

Update json data about a single product.

- **URL**

  localhost:3000/products/:_id

- **Method:**

  `PUT`

- **URL Params**

  **Required:**

  None

- **Data Params**

  `name=[string]`
  `description=[string]`
  `unitPrice=[desimal]`
  `handOnQuantity=[integer]`
  `handOnQuantity=[string]`

- **Success Response:**

  - **Code:** 200 <br />
    **Content:** `{  _id : "60a96d74d2916822287f86c7", name : "iPhone 8", description : "Brand new condition" unitPrice : "56000"  , handOnQuantity : "50" , imagePath : "/assets/products/60a96d74d2916822287f86c7.jpeg"  }`

- **Error Response:**

  - **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Product doesn't exist" }`

  OR

  - **Code:** 401 UNAUTHORIZED <br />
    **Content:**  `{ error : "Protected resource, use Authorization header to get access." }`

- **Sample Call:**

  ```javascript
  $.ajax({
    url: "/products/60a96d74d2916822287f86c7",
    dataType: "json",
    type: "PUT",
    success: function (r) {
      console.log(r);
    },
  });
  ```

&nbsp;

## **Delete Product By ID**

---

Delete json data about a single product.

- **URL**

  localhost:3000/products/:_id

- **Method:**

  `GET`

- **URL Params**

  **Required:**

  `id=[string]`

- **Data Params**

  None

- **Success Response:**

  - **Code:** 200 <br />
    **Content:** `{  _id : "60a96d74d2916822287f86c7", name : "iPhone 8", description : "Brand new condition" unitPrice : "56000"  , handOnQuantity : "50" , imagePath : "/assets/products/60a96d74d2916822287f86c7.jpeg"  }`

- **Error Response:**

  - **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Product doesn't exist" }`

  OR

  - **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Protected resource, use Authorization header to get access." }`

- **Sample Call:**

  ```javascript
  $.ajax({
    url: "/products/60a96d74d2916822287f86c7",
    dataType: "json",
    type: "DELETE",
    success: function (r) {
      console.log(r);
    },
  });
  ```
