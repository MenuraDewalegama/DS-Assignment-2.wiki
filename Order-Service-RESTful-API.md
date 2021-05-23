<!-- ## **Get All Orders**

Returns json data about all orders.

- **URL**

  localhost:3000/orders

- **Method:**

  `GET`

- **URL Params**

  **Required:**

  None

- **Data Params**

  None

- **Success Response:**

  - **Code:** 200 <br />
    **Content:** `[{ _id : "60a96d74d2916822287f86c7", name : "iPhone 8", description : "Brand new condition" unitPrice : "56000"  , handOnQuantity : "50" , imagePath : "/assets/orders/60a96d74d2916822287f86c7.jpeg" },{ _id : "89a96d74d2916822287f86c8", name : "iPhone 9", description : "Brand new condition" unitPrice : "78000"  , handOnQuantity : "50" , imagePath : "/assets/orders/89a96d74d2916822287f86c8.jpeg" }]`

- **Error Response:**

  - **Code:** 500 INTERNAL SERVER ERROR <br />
    **Content:**

  OR

  - **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Protected resource, use Authorization header to get access." }`

- **Sample Call:**

  ```javascript
  $.ajax({
    url: "/orders",
    type: "GET",
    success: function (r) {
      console.log(r);
    },
  });
  ```

&nbsp;

## **Get Order By ID**

---

Returns json data about a single order.

- **URL**

  localhost:3000/orders/:id

- **Method:**

  `GET`

- **URL Params**

  **Required:**

  `id=[string]`

- **Data Params**

  None

- **Success Response:**

  - **Code:** 200 <br />
    **Content:** `{  _id : "60a96d74d2916822287f86c7", name : "iPhone 8", description : "Brand new condition" unitPrice : "56000"  , handOnQuantity : "50" , imagePath : "/assets/orders/60a96d74d2916822287f86c7.jpeg" }`

- **Error Response:**

  - **Code:** 404 NOT FOUND <br />
    **Content:** `{  error : "Order doesn't exist" }`

  OR

  - **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Protected resource, use Authorization header to get access." }`

- **Sample Call:**

  ```javascript
  $.ajax({
    url: "/orders/60a96d74d2916822287f86c7",
    type: "GET",
    success: function (r) {
      console.log(r);
    },
  });
  ``` -->

&nbsp;

## **Add New Order **

---

Add json data about a single order.

- **URL**

  localhost:3000/orders:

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
    **Content:**  `{ customer: "/users/609bd28f6867543e3833ba32", orderDetails: [{ product: "/products/609948a81cfac379e18794d4", unitPrice : 1750, orderedQuantity : 5}, { product : "/products/609948da1cfac379e18794d7", unitPrice : 500.78, orderedQuantity : 6}], deliveryDetails : "123, Dam street,Gothom."}`
}`

- **Error Response:**

  - **Code:** 500 INTERNAL SERVER ERROR <br />
    **Content:** 

  OR

  - **Code:** 401 UNAUTHORIZED <br />
    **Content:**  `{ error : "Protected resource, use Authorization header to get access." }`

- **Sample Call:**

  ```javascript
  $.ajax({
    url: "/orders",
    dataType: "json",
    type: "POST",
    success: function (r) {
      console.log(r);
    },
  });
  ```

  &nbsp;
<!-- 
## **Update An Existing Order**

---

Update json data about a single order.

- **URL**

  localhost:3000/orders/:_id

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
    **Content:** `{  _id : "60a96d74d2916822287f86c7", name : "iPhone 8", description : "Brand new condition" unitPrice : "56000"  , handOnQuantity : "50" , imagePath : "/assets/orders/60a96d74d2916822287f86c7.jpeg"  }`

- **Error Response:**

  - **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Order doesn't exist" }`

  OR

  - **Code:** 401 UNAUTHORIZED <br />
    **Content:**  `{ error : "Protected resource, use Authorization header to get access." }`

- **Sample Call:**

  ```javascript
  $.ajax({
    url: "/orders/60a96d74d2916822287f86c7",
    dataType: "json",
    type: "PUT",
    success: function (r) {
      console.log(r);
    },
  });
  ```

&nbsp;

## **Delete Order By ID**

---

Delete json data about a single order.

- **URL**

  localhost:3000/orders/:_id

- **Method:**

  `GET`

- **URL Params**

  **Required:**

  `id=[string]`

- **Data Params**

  None

- **Success Response:**

  - **Code:** 200 <br />
    **Content:** `{  _id : "60a96d74d2916822287f86c7", name : "iPhone 8", description : "Brand new condition" unitPrice : "56000"  , handOnQuantity : "50" , imagePath : "/assets/orders/60a96d74d2916822287f86c7.jpeg"  }`

- **Error Response:**

  - **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Order doesn't exist" }`

  OR

  - **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Protected resource, use Authorization header to get access." }`

- **Sample Call:**

  ```javascript
  $.ajax({
    url: "/orders/60a96d74d2916822287f86c7",
    type: "DELETE",
    success: function (r) {
      console.log(r);
    },
  });
  ``` -->
