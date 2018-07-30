## Create user

<table>
<tr>
  <th>URL</td>
  <td>POST <code>/api/users</code></td>
</tr>
<tr>
  <th>Parameters</td>
  <td>
    <b>Required:</b><br>
    <code>user[email]</code> - The user's email <br>
    <code>user[password]</code> - The user's password <br>
    <code>user[password_confirmation]</code> - Confirmation of the password<br>
    <b>Optional:</b><br>
    <code>user[first_name]</code><br>
    <code>user[last_name]</code>
  </td>
</tr>
<tr>
  <th>Success Response</td>
  <td>
    <b>201 - Created</b>
    <pre>{ "id": "5a9b89f3-b5de-4df1-922d-53f7fdac1e42",
  "email": "example@kyokan.io",
  "first_name": "John",
  "last_name": "Doe",
  "wallet_address": null,
  "jwt": "TOKEN" }</pre>
  </td>
</tr>
<tr>
  <th>Error Response</td>
  <td>
    <b>422 - Unprocessable Entity</b>
    <pre>{ "errors": {
    "email": [ "has invalid format" ]
} }</pre>
  </td>
</tr>
<tr>
  <th>Sample Request Body</td>
  <td>
    <pre>{ "user": {
    "email": "example@kyokan.io",
    "password": "hunter2",
    "password_confirmation": "hunter2"
} }</pre>
  </td>
</tr>
</table>

## Authenticate user

<table>
<tr>
  <th>URL</td>
  <td>POST <code>/api/users/authenticate</code></td>
</tr>
<tr>
  <th>Parameters</td>
  <td>
    <b>Required:</b><br>
    <code>email</code> - The user's email <br>
    <code>password</code> - The user's password
  </td>
</tr>
<tr>
  <th>Success Response</td>
  <td>
    <b>200 - OK</b>
    <pre>{ "id": "5a9b89f3-b5de-4df1-922d-53f7fdac1e42",
  "email": "example@kyokan.io",
  "first_name": "John",
  "last_name": "Doe",
  "wallet_address": null,
  "jwt": "TOKEN" }</pre>
  </td>
</tr>
<tr>
  <th>Error Response</td>
  <td>
    <b>401 - Unauthorized</b>
    <pre>{ "errors": {
    "detail": "Unauthorized"
} }</pre>
  </td>
</tr>
<tr>
  <th>Sample Request Body</td>
  <td>
    <pre>{ "email": "example@kyokan.io",
    "password": "hunter2"
} }</pre>
  </td>
</tr>
</table>

## Update user

<table>
<tr>
  <th>URL</td>
  <td>PUT <code>/api/users</code></td>
</tr>
<tr>
  <th>Parameters</td>
  <td>
    <b>Optional:</b><br>
    <code>user[email]</code><br>
    <code>user[password]</code><br>
    <code>user[password_confirmation]</code><br>
    <code>user[first_name]</code><br>
    <code>user[last_name]</code>
  </td>
</tr>
<tr>
  <th>Success Response</td>
  <td>
    <b>200 - OK</b>
    <pre>{ "id": "5a9b89f3-b5de-4df1-922d-53f7fdac1e42",
  "email": "example@kyokan.io",
  "first_name": "John",
  "last_name": "Doe",
  "wallet_address": null }</pre>
  </td>
</tr>
<tr>
  <th>Error Response</td>
  <td>
    <b>422 - Unprocessable Entity</b>
    <pre>{ "errors": {
    "email": [ "has invalid format" ]
} }</pre>
  </td>
</tr>
<tr>
  <th>Error Response</td>
  <td>
    <b>401 - Unauthorized</b>
    <pre>{ "errors": {
    "detail": "Unauthorized"
} }</pre>
  </td>
</tr>
<tr>
  <th>Sample Request Body</td>
  <td>
    <pre>{ "user": {
    "first_name": "John",
    "last_name": "Doe"
} }</pre>
  </td>
</tr>
</table>