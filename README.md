# Backend Development Project

A **backend-focused learning project** built with Node.js, Express.js, MongoDB, and related backend technologies.

The current project focuses on building APIs for creating posts by uploading an **image and caption**. A frontend will be added later.

## 🛠️ Tech Stack

* **Node.js**
* **Express.js**
* **MongoDB**
* **Mongoose**
* **Multer**
* **ImageKit**
* **REST APIs**
* **Postman**

## 🚀 Current Features

* Image upload
* Caption upload
* Create posts
* Retrieve posts using GET API
* MongoDB database integration
* Image storage using **ImageKit**
* REST API development
* API testing using **Postman**

## 📂 Project Structure

```text
Project_1/
│
├── backend/
│   ├── src/
│   ├── package.json
│   ├── package-lock.json
│   └── server.js
│
├── frontend/          # Coming soon
│
├── .gitignore
└── README.md
```

## 📦 Backend Setup

Navigate to the backend folder:

```bash
cd backend
```

Initialize the Node.js project:

```bash
npm init -y
```

Install the main dependencies:

```bash
npm i express mongoose
```

Install Multer for handling file uploads:

```bash
npm i multer
```

Install ImageKit for image storage:

```bash
npm i @imagekit/nodejs
```

Install dotenv for environment variables:

```bash
npm i dotenv
```

Install Nodemon for development:

```bash
npm i -D nodemon
```

If you clone this repository and the dependencies are already listed in `package.json`, simply run:

```bash
npm install
```

## 🔐 Environment Variables

Create a `.env` file inside the `backend` folder and add the required credentials:

```env
MONGO_URI=your_mongodb_connection_string
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
```

**Never commit your `.env` file or credentials to GitHub.**

## ▶️ Running the Backend

Start the server normally:

```bash
node server.js
```

Or use Nodemon during development:

```bash
npx nodemon server.js
```

The backend currently runs on:

```text
http://localhost:3000
```

## 🧪 API Testing

The APIs are tested using **Postman**.

### Create Post

**Method:**

```text
POST
```

**Endpoint:**

```text
/create-posts
```

Use `form-data` in Postman:

| Key       | Type | Value           |
| --------- | ---- | --------------- |
| `image`   | File | Select an image |
| `caption` | Text | Enter a caption |

The image is processed using **Multer**, uploaded to **ImageKit**, and the post information is stored in **MongoDB**.

### Get Posts

**Method:**

```text
GET
```

**Endpoint:**

```text
/posts
```

This endpoint retrieves the posts stored in the MongoDB database.

## 🔄 Project Flow

```text
Client
   ↓
POST Request
   ↓
Express.js
   ↓
Multer
   ↓
Image Upload
   ↓
ImageKit
   ↓
MongoDB
   ↓
Post Created
```

## 🔮 Future Plans

* Build the frontend
* Connect frontend with the backend
* Display uploaded posts
* Add more post-related APIs
* Improve the overall application

## 🎯 Purpose

This project is primarily created for **learning and practicing backend development**.

It documents my progress while learning **Node.js, Express.js, MongoDB, REST APIs, file uploads, and third-party services such as ImageKit**.
