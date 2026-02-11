## Portfolio Backend API

This is the backend server for my personal portfolio website.  
It handles contact form submissions and sends emails directly to my inbox using Node.js and Nodemailer.

### Purpose

The purpose of this backend is to:
- Receive messages from the portfolio contact form
- Send those messages to my email
- Provide a simple API for communication between the frontend and email service

### Technologies Used

- Node.js
- Express.js
- Nodemailer
- CORS
- dotenv (for environment variables)
- Gmail SMTP service

### Features

- API status route (`/`)
- Contact form endpoint (`/contact`)
- Sends email notifications when a user submits the form
- Uses environment variables for security

### API Endpoints

### GET `/`
Returns a message confirming the API is running.

### POST `/contact`
Accepts user contact data and sends it as an email.

**Request body example:**
json
{
  "name": "John Doe",
  "email": "john@example.com",
  "message": "Hello, I like your portfolio!"
}
