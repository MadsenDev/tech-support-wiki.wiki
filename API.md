# Tech Support Wiki API Documentation

## Table of Contents

1.  [Overview](#overview)
2.  [Categories](#categories)
3.  [Guides](#guides)
4.  [Languages](#languages)
5.  [Tags](#tags)
6.  [Users](#users)
7.  [Permissions](#permissions)
8.  [Rank Permissions](#rank-permissions)
9.  [Ranks](#ranks)
10. [Settings](#settings)
11. [Themes](#themes)
12. [Theme Options](#theme-options)

---

## Overview

This API provides access to resources for the Tech Support Wiki, including categories, guides, languages, tags, and users.

**Base URL**: `/api`

---

## Categories

### **Create Category**

- **URL**: `/categories/create.php`
- **Method**: `POST`
- **Data Params**: 
    ```json
    {
        "name": "string",
        "parent_id": "integer",
        "description": "string"
    }
    ```

### **Read Categories**

- **URL**: `/categories/read.php`
- **Method**: `GET`

### **Read Single Category**

- **URL**: `/categories/read_single.php?id={id}`
- **Method**: `GET`

### **Update Category**

- **URL**: `/categories/update.php`
- **Method**: `PUT`
- **Data Params**: 
    ```json
    {
        "id": "integer",
        "name": "string",
        "parent_id": "integer",
        "description": "string"
    }
    ```

### **Delete Category**

- **URL**: `/categories/delete.php`
- **Method**: `DELETE`
- **Data Params**: 
    ```json
    {
        "id": "integer"
    }
    ```

---

## Guides

### **Create Guide**

- **URL**: `/guides/create.php`
- **Method**: `POST`
- **Data Params**: 
    ```json
    {
        "title": "string",
        "creator_id": "integer",
        "category_id": "integer",
        "content": "string",
        "full_page": "boolean"
    }
    ```

### **Read Guides**

- **URL**: `/guides/read.php`
- **Method**: `GET`

### **Read Single Guide**

- **URL**: `/guides/read_single.php?id={id}`
- **Method**: `GET`

### **Update Guide**

- **URL**: `/guides/update.php`
- **Method**: `PUT`
- **Data Params**: 
    ```json
    {
        "id": "integer",
        "title": "string",
        "category_id": "integer",
        "content": "string",
        "full_page": "boolean"
    }
    ```

### **Delete Guide**

- **URL**: `/guides/delete.php`
- **Method**: `DELETE`
- **Data Params**: 
    ```json
    {
        "id": "integer"
    }
    ```

### **Create Guide Update Log**

- **URL**: `/guides/updates/create.php?guide_id={guide_id}&updater_id={updater_id}`
- **Method**: `POST`

### **Create or Update Guide View**

- **URL**: `/guides/views/create.php?guide_id={guide_id}`
- **Method**: `POST`

- **URL**: `/guides/views/update_duration.php?guide_id={guide_id}&duration={duration}`
- **Method**: `PUT`

---

## Languages

### **Create Language**

- **URL**: `/languages/create.php`
- **Method**: `POST`
- **Data Params**: 
    ```json
    {
        "language": "string",
        "language_code": "string"
    }
    ```

### **Read Languages**

- **URL**: `/languages/read.php`
- **Method**: `GET`

### **Read Single Language**

- **URL**: `/languages/read_single.php?id={id}`
- **Method**: `GET`

### **Update Language**

- **URL**: `/languages/update.php`
- **Method**: `PUT`
- **Data Params**: 
    ```json
    {
        "id": "integer",
        "language": "string",
        "language_code": "string"
    }
    ```

### **Delete Language**

- **URL**: `/languages/delete.php`
- **Method**: `DELETE`
- **Data Params**: 
    ```json
    {
        "id": "integer"
    }
    ```

---

## Tags

### **Create Tag**

- **URL**: `/tags/create.php`
- **Method**: `POST`
- **Data Params**: 
    ```json
    {
        "name": "string"
    }
    ```

### **Read Tags**

- **URL**: `/tags/read.php`
- **Method**: `GET`

### **Read Single Tag**

- **URL**: `/tags/read_single.php?id={id}`
- **Method**: `GET`

### **Update Tag**

- **URL**: `/tags/update.php`
- **Method**: `PUT`
- **Data Params**: 
    ```json
    {
        "id": "integer",
        "name": "string"
    }
    ```

### **Delete Tag**

- **URL**: `/tags/delete.php`
-

 **Method**: `DELETE`
- **Data Params**: 
    ```json
    {
        "id": "integer"
    }
    ```

---

## Users

### Create a User

- **Endpoint**: `/api/users/create.php`
- **Method**: `POST`
- **Request Body**: 
  ```json
  {
    "username": "string",
    "password": "string",
    "email": "string",
    "rank_id": 1
  }
  ```
  
### Read Users

- **Endpoint**: `/api/users/read.php`
- **Method**: `GET`

### Read Single User

- **Endpoint**: `/api/users/read_single.php`
- **Method**: `GET`
- **Query Parameters**: `id: int`

### Update a User

- **Endpoint**: `/api/users/update.php`
- **Method**: `POST`
- **Data Params**: 
  ```json
  {
    "id": "int",
    "username": "string",
    "email": "string"
  }
  ```

### Delete a User

- **Endpoint**: `/api/users/delete.php`
- **Method**: `POST`
- **Data Params**: 
  ```json
  {
    "id": "int"
  }
  ```

### Login

- **Endpoint**: `/api/users/login.php`
- **Method**: `POST`
- **Data Params**: 
  ```json
  {
    "username": "string",
    "password": "string"
  }
  ```

### Logout

- **Endpoint**: `/api/users/logout.php`
- **Method**: `POST`

### Reset Password

- **Endpoint**: `/api/users/reset_password.php`
- **Method**: `POST`
- **Data Params**: 
  ```json
  {
    "email": "string"
  }
  ```

---

## Permissions

### Create a Permission

- **Endpoint**: `/api/permissions/create.php`
- **Method**: `POST`
- **Data Params**: 
  ```json
  {
    "name": "string",
    "description": "string"
  }
  ```
  
### Read Permissions

- **Endpoint**: `/api/permissions/read.php`
- **Method**: `GET`

### Read Single Permission

- **Endpoint**: `/api/permissions/read_single.php`
- **Method**: `GET`
- **Query Parameters**: `id: int`

### Update a Permission

- **Endpoint**: `/api/permissions/update.php`
- **Method**: `POST`
- **Data Params**: 
  ```json
  {
    "id": "int",
    "name": "string",
    "description": "string"
  }
  ```

### Delete a Permission

- **Endpoint**: `/api/permissions/delete.php`
- **Method**: `POST`
- **Data Params**: 
  ```json
  {
    "id": "int"
  }
  ```

---

## Rank Permissions

### Create a Rank Permission

- **Endpoint**: `/api/permissions/rank_permissions/create.php`
- **Method**: `POST`
- **Data Params**:  
  ```json
  {
    "rank_id": "int",
    "permission_id": "int"
  }
  ```
  
### Read Rank Permissions

- **Endpoint**: `/api/permissions/rank_permissions/read.php`
- **Method**: `GET`

### Update a Rank Permission

- **Endpoint**: `/api/permissions/rank_permissions/update.php`
- **Method**: `POST`
- **Data Params**: 
  ```json
  {
    "rank_id": "int",
    "permission_id": "int"
  }
  ```

### Delete a Rank Permission

- **Endpoint**: `/api/permissions/rank_permissions/delete.php`
- **Method**: `POST`
- **Data Params**: 
  ```json
  {
    "rank_id": "int",
    "permission_id": "int"
  }
  ```

---

## Ranks

### Create a Rank

- **Endpoint**: `/api/ranks/create.php`
- **Method**: `POST`
- **Data Params**: 
  ```json
  {
    "title": "string"
  }
  ```
  
### Read Ranks

- **Endpoint**: `/api/ranks/read.php`
- **Method**: `GET`

### Update a Rank

- **Endpoint**: `/api/ranks/update.php`
- **Method**: `POST`
- **Data Params**: 
  ```json
  {
    "id": "int",
    "title": "string"
  }
  ```

### Delete a Rank

- **Endpoint**: `/api/ranks/delete.php`
- **Method**: `POST`
- **Data Params**: 
  ```json
  {
    "id": "int"
  }
  ```

---

## Settings

### Create a Setting

- **Endpoint**: `/api/settings/create.php`
- **Method**: `POST`
- **Data Params**: 
  ```json
  {
    "name": "string",
    "value": "string"
  }
  ```
  
### Read Settings

- **Endpoint**: `/api/settings/read.php`
- **Method**: `GET`

### Read Single Setting

- **Endpoint**: `/api/settings/read_single.php`
- **Method**: `GET`
- **Query Parameters**: `id: int`

### Update a Setting

- **Endpoint**: `/api/settings/update.php`
- **Method**: `POST`
- **Data Params**: 
  ```json
  {
    "id": "int",
    "name": "string",
    "value": "string"
  }
  ```

### Delete a Setting

- **Endpoint**: `/api/settings/delete.php`
- **Method**: `POST`
- **Data Params**: 
  ```json
  {
    "id": "int"
  }
  ```

---

## Themes

### Create a Theme

- **Endpoint**: `/api/themes/create.php`
- **Method**: `POST`
- **Data Params**: 
  ```json
  {
    "title": "string",
    "filename": "string"
  }
  ```
  
### Read Themes

- **Endpoint**: `/api/themes/read.php`
- **Method**: `GET`

### Read Single Theme

- **Endpoint**: `/api/themes/read_single.php`
- **Method**: `GET`
- **Query Parameters**: `id: int`

### Update a Theme

- **Endpoint**: `/api/themes/update.php`
- **Method**: `POST`
- **Data Params**: 
  ```json
  {
    "id": "int",
    "title": "string",
    "filename": "string"
  }
  ```

### Delete a Theme

- **Endpoint**: `/api/themes/delete.php`
- **Method**: `POST`
- **Data Params**: 
  ```json
  {
    "id": "int"
  }
  ```

---

## Theme Options

### Create a Theme Option

- **Endpoint**: `/api/themes/options/create.php`
- **Method**: `POST`
- **Data Params**: 
  ```json
  {
    "label": "string",
    "type": "string",
    "name": "string",
    "group_name": "string"
  }
  ```
  
### Read Theme Options

- **Endpoint**: `/api/themes/options/read.php`
- **Method**: `GET`

### Read Single Theme Option

- **Endpoint**: `/api/themes/options/read_single.php`
- **Method**: `GET`
- **Query Parameters**: `id: int`

### Update a Theme Option

- **Endpoint**: `/api/themes/options/update.php`
- **Method**: `POST`
- **Data Params**: 
  ```json
  {
    "id": "int",
    "label": "string",
    "type": "string",
    "name": "string",
    "group_name": "string"
  }
  ```

### Delete a Theme Option

- **Endpoint**: `/api/themes/options/delete.php`
- **Method**: `POST`
- **Data Params**: 
  ```json
  {
    "id": "int"
  }
  ```