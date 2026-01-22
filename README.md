# Chat App

A real-time chat application built with React and Node.js, featuring user authentication, message management, and user avatars.

## Features

- **User Authentication**: Register and login with email and password
- **Real-time Messaging**: Send and receive messages in real-time
- **User Profiles**: Set custom avatars for user profiles
- **Contact List**: View all available users and select contacts to chat with
- **Responsive Design**: Works on desktop and mobile devices

## Project Structure

```
chat-app/
├── client/                 # React frontend
│   ├── public/
│   ├── src/
│   │   ├── components/    # React components
│   │   ├── pages/         # Page components
│   │   ├── utils/         # Utility functions
│   │   ├── assets/        # Static assets
│   │   ├── App.js
│   │   ├── index.js
│   │   └── index.css
│   └── package.json
│
├── server/                 # Node.js backend
│   ├── controllers/       # Route controllers
│   ├── models/            # Database models
│   ├── routes/            # API routes
│   ├── index.js
│   └── package.json
│
└── README.md
```

## Technologies Used

### Frontend
- **React**: UI library
- **Axios**: HTTP client for API calls
- **React Router**: Client-side routing

### Backend
- **Node.js**: JavaScript runtime
- **Express.js**: Web framework
- **Socket.io**: Real-time communication
- **MongoDB**: Database
- **Mongoose**: MongoDB ODM

## Prerequisites

- Node.js (v14 or higher)
- npm (v6 or higher)
- MongoDB
- Git

## Installation

### 1. Clone the Repository
```bash
git clone https://github.com/Yaswanthkumarreddyundela/Chat-app.git
cd chat-app
```

### 2. Install Backend Dependencies
```bash
cd server
npm install
```

### 3. Install Frontend Dependencies
```bash
cd ../client
npm install
```

## Configuration

### Backend Setup
1. Create a `.env` file in the `server` directory
2. Add your MongoDB connection URI and other environment variables:
```
MONGO_URI=your_mongodb_uri
PORT=5000
```

### Frontend Setup
1. Configure the API routes in `client/src/utils/APIRoutes.js` to point to your backend URL

## Running the Application

### Start the Backend Server
```bash
cd server
npm start
```
The server will run on `http://localhost:5000`

### Start the Frontend Development Server
In a new terminal:
```bash
cd client
npm start
```
The app will open at `http://localhost:3000`

## Usage

1. **Register**: Create a new account with your email and password
2. **Set Avatar**: Upload or select an avatar for your profile
3. **Chat**: Select a contact from the contacts list to start chatting
4. **Send Messages**: Type your message and send it in real-time
5. **Logout**: Use the logout button to exit the application

## API Routes

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login user

### Messages
- `POST /api/messages/addmsg` - Send a message
- `GET /api/messages/getmsg` - Retrieve messages

### Users
- `GET /api/users/allusers` - Get all users
- `POST /api/users/setavatar` - Set user avatar

## Contributing

Feel free to fork this repository and submit pull requests for any improvements.

## License

This project is open source and available under the MIT License.

## Support

For issues or questions, please open an issue on the GitHub repository.
