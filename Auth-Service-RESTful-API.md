## **Auth API**

Returns a JSON Web Token.

- **URL**

  {BaseURL}/v1/auth

- **Method:**

  `POST`

- **URL Params**

  _Not Required_

- **Data Params**

  Basic authentication formated userID and password.

  | Property Name | Description                                            |
  | ------------- | ------------------------------------------------------ |
  | userID        | 24 charactors, should contain only letters and numbers |
  | password      | Text                                                   |
  |               |                                                        |

  &nbsp;  
  Post request should be sent to the Auth API URL. userID and password should be formated according to the Basic Authentication.

  | Basic Authentication Format | Description     |
  | --------------------------- | --------------- |
  | format                      | userID:password |

  &nbsp;

- **Success Response:**

  - **Code:** 200 <br />
    **Content:** `< JSON Web Token > `<br />
    **Content Type:** `Text`

- **Error Response:**

  - **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

- **Sample Call:**

  ```javascript
  // TODO: change the example
  $.ajax({
    url: "/users/1",
    dataType: "json",
    type: "GET",
    success: function (r) {
      console.log(r);
    },
  });
  ```
