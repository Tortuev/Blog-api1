# Blog API

A simple CRUD API for a blogging platform built with Node.js and MongoDB.

## Features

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