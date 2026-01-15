# Blog CRUD API

A simple, fully functional CRUD API for a blogging platform built with Node.js, Express, MongoDB, and Mongoose.

## Features

- **Create** blog posts with title, body, and optional author
- **Read** all blog posts or get a specific post by ID
- **Update** existing blog posts
- **Delete** blog posts
- Beautiful, responsive front-end interface
- Automatic timestamps (createdAt, updatedAt)
- Comprehensive error handling
- Data validation

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (running locally or remote connection)
- npm

## Installation

1. Clone the repository
   ```bash
   git clone <repository-url>
   cd Blog-api
   ```

2. Install dependencies
   ```bash
   npm install
   ```

## Configuration

Make sure MongoDB is running. By default, the application connects to:
```
mongodb://localhost:27017/blogdb
```

## Running the Application

Start the server:
```bash
npm start
```

The server will start on `http://localhost:3000`

Access the web interface at `http://localhost:3000` in your browser.

## API Endpoints

### Create a blog post
- **POST** `/blogs`
- Body:
  ```json
  {
    "title": "My First Blog",
    "body": "This is the content of my blog...",
    "author": "John Doe"  // optional, defaults to "Anonymous"
  }
  ```

### Get all blog posts
- **GET** `/blogs`

### Get a specific blog post
- **GET** `/blogs/:id`

### Update a blog post
- **PUT** `/blogs/:id`
- Body:
  ```json
  {
    "title": "Updated Title",
    "body": "Updated content...",
    "author": "Jane Doe"
  }
  ```

### Delete a blog post
- **DELETE** `/blogs/:id`

## Project Structure

```
Blog-api/
├── server.js           # Main server file with API routes
├── public/
│   └── index.html      # Front-end interface
├── package.json        # Project dependencies
└── .gitignore         # Git ignore file
```

## Technology Stack

- **Backend**: Node.js, Express.js
- **Database**: MongoDB with Mongoose ODM
- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Middleware**: CORS, Express JSON parser

## Author

Ramazan Talgatov

## License

ISC

- Create, Read, Update, Delete blog posts
- Data validation for required fields
- Error handling with appropriate HTTP status codes
- Simple front-end interface

## Installation

1. Clone the repository
2. Install dependencies: `npm install`
3. Ensure MongoDB is installed and running locally
4. Start the server: `npm start`

## Usage

- API endpoints:
  - POST /blogs: Create a new blog post
  - GET /blogs: Get all blog posts
  - GET /blogs/:id: Get a single blog post
  - PUT /blogs/:id: Update a blog post
  - DELETE /blogs/:id: Delete a blog post

- Front-end: Open http://localhost:3000 in your browser

## Blog Post Schema

- title: String (required)
- body: String (required)
- author: String (default: "Anonymous")
- createdAt: Date
- updatedAt: Date

## Testing

Use tools like Postman to test the API endpoints.