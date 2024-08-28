## Overview

The Recorder Feedback Controller App provides an API for managing user subscriptions to feedback lists. This document explains how an external service can use the provided API to:

1. Add and manage users.
2. Subscribe or unsubscribe users from email lists.
3. Retrieve user information and subscription details.

## Base URL

All API requests are made to the base URL of the Flask application. For example:

```
http://your-flask-app-url/api
```

Replace `http://your-flask-app-url` with the actual URL where your Flask app is hosted.

## Authentication

### API Token Authentication

For API requests, a token-based authentication is used. The token is configured in `SERVICE_API_TOKEN`.

- **Header Name:** `token`
- **Token Value:** [Your API Token] (configured in `SERVICE_API_TOKEN`)

### Example of Token Authentication

```http
GET /api/user/<external_key>
Host: your-flask-app-url
Authorization: Bearer YOUR_API_TOKEN
```

## API Endpoints

### 1. Add User

**Endpoint:** `/api/add_user`

**Method:** `POST`

**Description:** Adds a new user to the system.

**Request Body:**

```json
{
  "external_key": "unique_identifier",
  "name": "User Name",
  "email": "user@example.com"
}
```

**Response:**

- **Status 201:** User added successfully.
- **Status 400:** Bad request if required fields are missing.

**Example Request:**

```http
POST /api/add_user
Host: your-flask-app-url
Authorization: Bearer YOUR_API_TOKEN
Content-Type: application/json

{
  "external_key": "42523",
  "name": "Robert H",
  "email": "test@example.com"
}
```

### 2. Retrieve User Subscriptions

**Endpoint:** `/api/user/<external_key>`

**Method:** `GET`

**Description:** Retrieves a user’s subscriptions and email history.

**Response:**

```json
{
  "id": 1,
  "external_key": "42523",
  "name": "Robert H",
  "email": "test@example.com",
  "subscriptions": [
    {
      "email_list_id": 1,
      "date_subscribed": "2024-08-28T12:00:00"
    }
  ],
  "emails": [
    {
      "email_list_id": 1,
      "date_sent": "2024-08-28T12:00:00"
    }
  ]
}
```

**Example Request:**

```http
GET /api/user/42523
Host: your-flask-app-url
Authorization: Bearer YOUR_API_TOKEN
```

### 3. Add Subscription

**Endpoint:** `/api/add_subscription/<external_key>/<int:email_list_id>`

**Method:** `POST`

**Description:** Adds a subscription for a user to an email list.

**Response:**

- **Status 201:** Subscription added successfully.
- **Status 404:** User not found if the user does not exist.

**Example Request:**

```http
POST /api/add_subscription/42523/1
Host: your-flask-app-url
Authorization: Bearer YOUR_API_TOKEN
```

### 4. Remove Subscription

**Endpoint:** `/api/delete_subscription/<external_key>/<int:email_list_id>`

**Method:** `DELETE`

**Description:** Removes a subscription for a user from an email list.

**Response:**

- **Status 200:** Subscription removed successfully.
- **Status 404:** User not found if the user does not exist.

**Example Request:**

```http
DELETE /api/delete_subscription/42523/1
Host: your-flask-app-url
Authorization: Bearer YOUR_API_TOKEN
```

## Error Handling

The API responds with standard HTTP error codes to indicate issues:

- **400 Bad Request:** Missing or invalid data in the request.
- **401 Unauthorized:** Invalid or missing authentication token.
- **404 Not Found:** Resource (user or email list) does not exist.
- **500 Internal Server Error:** Unexpected server error.

## Data Format

All API responses are in JSON format, and requests should also be sent in JSON format where applicable.