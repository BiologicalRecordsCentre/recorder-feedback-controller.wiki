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

## Endpoints


### Lists

#### Get available lists

- **URL**: `/api/lists`
- **Method**: `GET`
- **Description**: Retrieves details for all available lists
- **Response**:
  - **Success**: `200 OK`
    ```json
    {
        "lists": [
            {
            "id": "integer",
            "name": "string",
            "description": "string"
            }
        ]
    }
    ```


### User Management

#### Create User

- **URL**: `/api/users`
- **Method**: `POST`
- **Description**: Creates a new user.
- **Request Body**:
  ```json
  {
    "external_key": "string",
    "name": "string",
    "email": "string"
  }
  ```
- **Response**:
  - **Success**: `201 Created`
    ```json
    {
      "message": "User added successfully"
    }
    ```
  - **Error**: `400 Bad Request`
    ```json
    {
      "error": "External key, name, and email are required"
    }
    ```

#### Get User by External Key

- **URL**: `/api/users/<external_key>`
- **Method**: `GET`
- **Description**: Retrieves user details by external key.
- **Response**:
  - **Success**: `200 OK`
    ```json
    {
      "id": "integer",
      "external_key": "string",
      "name": "string",
      "email": "string"
    }
    ```
  - **Error**: `404 Not Found`
    ```json
    {
      "error": "User not found"
    }
    ```

#### Update User

- **URL**: `/api/users/<external_key>`
- **Method**: `PUT`
- **Description**: Updates an existing user.
- **Request Body**:
  ```json
  {
    "external_key": "string",
    "name": "string",
    "email": "string"
  }
  ```
- **Response**:
  - **Success**: `200 OK`
    ```json
    {
      "message": "User updated successfully"
    }
    ```
  - **Error**: `400 Bad Request` or `404 Not Found`
    ```json
    {
      "error": "External key, name, and email are required"
    }
    ```

### User Subscriptions

#### Retrieve User Subscriptions

- **URL**: `/api/users/<external_key>/subscriptions`
- **Method**: `GET`
- **Description**: Retrieves all email lists and subscription status for a user.
- **Response**:
  - **Success**: `200 OK`
    ```json
    {
      "id": "integer",
      "external_key": "string",
      "name": "string",
      "subscriptions": [
        {
          "list_id": "integer",
          "list_name": "string",
          "list_description": "string",
          "subscribed": "boolean"
        }
      ]
    }
    ```
  - **Error**: `404 Not Found`
    ```json
    {
      "error": "User not found"
    }
    ```

#### Add Subscription

- **URL**: `/api/users/<external_key>/subscriptions`
- **Method**: `POST`
- **Description**: Adds a subscription for a user.
- **Request Body**:
  ```json
  {
    "email_list_id": "integer"
  }
  ```
- **Response**:
  - **Success**: `201 Created`
    ```json
    {
      "message": "Subscription added successfully"
    }
    ```
  - **Error**: `400 Bad Request` or `404 Not Found`
    ```json
    {
      "error": "Email list ID is required"
    }
    ```

#### Remove Subscription

- **URL**: `/api/users/<external_key>/subscriptions`
- **Method**: `DELETE`
- **Description**: Removes a subscription for a user.
- **Request Body**:
  ```json
  {
    "email_list_id": "integer"
  }
  ```
- **Response**:
  - **Success**: `200 OK`
    ```json
    {
      "message": "Subscription removed successfully"
    }
    ```
  - **Error**: `400 Bad Request` or `404 Not Found`
    ```json
    {
      "error": "Email list ID is required"
    }
    ```

## Error Handling

The API responds with standard HTTP error codes to indicate issues:

- **400 Bad Request:** Missing or invalid data in the request.
- **401 Unauthorized:** Invalid or missing authentication token.
- **404 Not Found:** Resource (user or email list) does not exist.
- **500 Internal Server Error:** Unexpected server error.

## Data Format

All API responses are in JSON format, and requests should also be sent in JSON format where applicable.