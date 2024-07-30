# License API (V1)
The license controller manages the creation, retrieval, and deletion of license keys within an application. Here's an overview of what each function and route is doing:
#### Base URL
```bash
/api/v1/licenses
```
#### Authentication
All endpoints require authentication. Only users with the `SYSTEM role` are authorized.

#### Middleware
**restrictTo(Role.SYSTEM)**: Restricts access to users with the `SYSTEM role`.

#### License Model
The License model represents a license key in the system. It contains the following properties:
- `id (string)`: The unique identifier for the school to which the license belongs.
- `key (string)`: The actual license key.
- `total_licenses (number)`: The total number of licenses available.
- `used_licenses (number)`: The number of licenses that have been used.
- `subscription_level (LicenseSubScriptionLevel)`: The subscription level associated - with the license (e.g., "basic", "premium").
- `expiration_date (string)`: The date when the license expires, formatted as a string (e.g., "2024-12-31").
- `user_id (string)`: The ID of the user who created the license.
- `created_at (string)`: The date and time when the license was created, formatted as a string (e.g., "2024-07-30T12:34:56Z").
- `updated_at (string)`: The date and time when the license was last updated, formatted as a string (e.g., "2024-07-30T12:34:56Z").
- `admin_id (string)`: The ID of the admin who manages the license.
- `school_name (string)`: The name of the school associated with the license.

#### LicenseRecord Model
The LicenseRecord model represents an individual record within the sub-collection of a license. It contains the following properties:

- `id (string)`: The unique identifier for the user who activated the license.
- `license_key (string)`: The key of the license that was activated.
- `activated_at (string)`: The date and time when the license was activated, formatted as a string (e.g., "2024-07-30T12:34:56Z").

#### LicenseSubScriptionLevel Enum
The LicenseSubScriptionLevel enum defines the different levels of subscription available for a license. It contains the following values:

- `BASIC`: Represents the basic subscription level.
- `PREMIUM`: Represents the premium subscription level.
- `ENTERPRISE`: Represents the enterprise subscription level.

## Endpoints

### Create License Key
Create a new license key.
```bash
POST /api/v1/licenses
```
#### Request Body
- `total_licenses (integer)`: The total number of licenses.
- `subscription_level (string)`: The subscription level (e.g., "basic", "premium").
- `school_name (string)`: The name of the school.
- `admin_id (string)`: The ID of the admin.
#### Example
```JSON
{
  "total_licenses": 100,
  "subscription_level": "premium",
  "school_name": "School Name",
  "admin_id": "adminId"
}
```
#### Response
- `201 Created`: Returns a success message and the created license.
```JSON
{
  "message": "License key created successfully",
  "license": {
    "totalLicense": 100,
    "subscriptionLevel": "premium",
    "userId": "userId",
    "adminId": "adminId",
    "schoolName": "School Name"
  }
}
```
#### Errors
- `400 Bad Request`: If any required field is missing or invalid.
- `403 Unauthorized`: If the user is not authenticated or doesn't have the `SYSTEM role.`
- `500 Internal Server Error`: If there is a server error.

### Get All Licenses
Retrieve all license keys.
#### API route
```bash
GET /api/v1/licenses
```
#### Response:
```JSON
{
  "length": 2,
  "data": [
    {
      "subscription_level": "premium",
      "updated_at": "2024-07-29T09:20:37.077Z",
      "user_id": "s0UgRwJXKDg7N18f8aYqBfUCiHO2",
      "admin_id": "s0UgRwJXKDg7N18f8aYqBfUCiHO2",
      "created_at": "2024-07-29T09:20:37.077Z",
      "school_name": "Passakorn's School",
      "total_licenses": 10,
      "used_licenses": 0,
      "expiration_date": "2024-07-30T09:20:37.076Z",
      "key": "cedb85f5-46e0-43e5-a4bd-436df0aadaf2",
      "id": "VWTR5QgCtr2JiYPCONMo"
    },
    {
      "subscription_level": "basic",
      "updated_at": "2024-07-29T07:53:10.429Z",
      "user_id": "s0UgRwJXKDg7N18f8aYqBfUCiHO2",
      "admin_id": "s0UgRwJXKDg7N18f8aYqBfUCiHO2",
      "created_at": "2024-07-29T07:53:10.429Z",
      "school_name": "School",
      "total_licenses": 10,
      "used_licenses": 0,
      "expiration_date": "2024-07-30T07:53:10.428Z",
      "key": "b5f28d49-2fda-4191-ad10-2fdf07fc2644",
      "id": "a09ZapmtsKqmJxwHVGMN"
    }
  ]
}
```
#### Errors
- `400 Bad Request`: If any required field is missing or invalid.
- `403 Unauthorized`: If the user is not authenticated or doesn't have the `SYSTEM role.`
- `500 Internal Server Error`: If there is a server error.

Select some fields.
```bash
GET /api/v1/licenses?select=["id","school_name","total_licenses","used_licenses"]&limit=2
```
response
```JSON
{
  "length": 8,
  "data": [
    {
      "school_name": "Passakorn's School",
      "id": "VWTR5QgCtr2JiYPCONMo",
      "total_licenses": 10,
      "used_licenses": 0
    },
    {
      "school_name": "School",
      "id": "a09ZapmtsKqmJxwHVGMN",
      "total_licenses": 10,
      "used_licenses": 0
    }
  ]
}
```

## Endpoint for Individual License
### Delete license
Delete a license key by its ID.
```bash
/api/v1/license/[id]
```
#### Path Parameters:
- `id (string)`: The ID of the license to delete.
#### Response
```JSON
{
  "message": "License key deleted successfully"
}
```
#### Errors
- `400 Bad Request`: If any required field is missing or invalid.
- `403 Unauthorized`: If the user is not authenticated or doesn't have the `SYSTEM role.`
- `500 Internal Server Error`: If there is a server error.


