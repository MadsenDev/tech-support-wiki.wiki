# Tech Support Wiki API Documentation

## Table of Contents

1. [Overview](#overview)
2. [Categories](#categories)
3. [Guides](#guides)
4. [Languages](#languages)
5. [Tags](#tags)
6. [Users](#users)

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

Note: Currently, the Users API is not implemented.

---