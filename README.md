
# README for EProject-Phase-1

## 1. Project Overview

EProject-Phase-1 is a project that implements user registration, login, and product management through a REST API. The project allows users to interact with products, make purchases, and view a dashboard.

## 2. Installation Instructions

To set up and run the project, follow these steps:

1. Install necessary dependencies using npm:
   ```bash
   npm install
   ```
2. Start the server:
   ```bash
   npm start
   ```

The server should be running on `http://localhost:3003`.

## 3. Setting up the API

The following endpoints are provided for different functionalities:

- **POST** `/auth/register` - Register a new user.
- **POST** `/auth/login` - Login an existing user.
- **GET** `/auth/dashboard` - View the dashboard (requires authentication).
- **POST** `/products/api/products` - Create a new product.
- **GET** `/products/api/products` - Retrieve a list of products.
- **POST** `/products/api/products/buy` - Purchase a product and create an order.

## 4. Postman Test Instructions

Below are the steps to test the API using Postman, as shown in the images you uploaded.

### 4.1 Registering a User
- Method: **POST**
- URL: `http://localhost:3003/auth/register`
- Body (JSON):
  ```json
  {
    "username": "duyen",
    "password": "123"
  }
  ```
![alt text](img/image.png)

### 4.2 Logging in
- Method: **POST**
- URL: `http://localhost:3003/auth/login`
- Body (JSON):
  ```json
  {
    "username": "duyen",
    "password": "123"
  }
  ```
![alt text](img/image1.png)
![alt text](img/image2.png)

- The response will return a token which should be used in subsequent requests.

### 4.3 Accessing Protected Routes
- Method: **GET**
- URL: `http://localhost:3003/auth/dashboard`
- Headers:
  ```
  Key: x-auth-token
  Value: <JWT_TOKEN>  // Replace with the token received from login
  ```
![alt text](img/image3.png)

### 4.4 Creating a Product
- Method: **POST**
- URL: `http://localhost:3003/products/api/products`
- Body (JSON):
  ```json
  {
    "name": "apples",
    "price": 20,
    "description": "fruit"
  }
  ```
![alt text](img/image4.png)

### 4.5 Retrieving Products
- Method: **GET**
- URL: `http://localhost:3003/products/api/products`
![alt text](img/image5.png)

### 4.6 Purchasing a Product
- Method: **POST**
- URL: `http://localhost:3003/products/api/products/buy`
- Body (JSON):
  ```json
  {
    "ids": ["<product_id>"]
  }
  ```
![alt text](img/image6.png)

## 5. Conclusion

This README provides the basic setup and instructions for interacting with the EProject-Phase-1 API. You can use the Postman tool to test the different endpoints and verify the API functionality.
