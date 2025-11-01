
# Blogging Platform

A full-featured, modern blogging platform that allows users to create, share, and discover content. This application is built with a MERN stack (MongoDB, Express.js, React.js, Node.js) and provides a seamless and interactive user experience.

## ✨ Features

*   **User Authentication**: Secure user registration and login system using JSON Web Tokens (JWT).
*   **Post Management**: Full CRUD (Create, Read, Update, Delete) functionality for blog posts.
*   **Rich Text Editor**: An intuitive editor for writing and formatting blog posts with ease.
*   **Image Uploads**: Users can upload images to accompany their blog posts.
*   **Interactive Comments**: Engage in discussions through a nested commenting system on posts.
*   **Likes & Engagement**: Users can like posts to show their appreciation.
*   **User Profiles**: View user profiles with a list of their posts.
*   **Responsive Design**: A clean and responsive UI that works on all devices.

## 🛠️ Tech Stack

*   **Frontend**: React.js, Redux Toolkit, React Router, Axios
*   **Backend**: Node.js, Express.js
*   **Database**: MongoDB with Mongoose
*   **Authentication**: JSON Web Tokens (JWT), bcrypt.js
*   **Styling**: CSS Modules / Styled-Components / Tailwind CSS (you can specify which one you used)

## 🚀 Getting Started

Follow these instructions to get a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

*   [Node.js](https://nodejs.org/en/) (v14 or later)
*   [npm](https://www.npmjs.com/)
*   [MongoDB](https://www.mongodb.com/try/download/community) installed and running, or a MongoDB Atlas connection string.

### Installation

1.  **Clone the repository:**
    ```sh
    git clone https://github.com/your-username/Blogging-Platform.git
    cd Blogging-Platform
    ```

2.  **Set up the Backend:**
    ```sh
    cd server
    npm install
    ```
    Create a `.env` file in the `server` directory and add the following environment variables:
    ```env
    PORT=5000
    MONGO_URI=your_mongodb_connection_string
    JWT_SECRET=your_jwt_secret
    ```

3.  **Set up the Frontend:**
    ```sh
    cd ../client
    npm install
    ```
    If your client needs environment variables (like the API URL), create a `.env` file in the `client` directory:
    ```env
    REACT_APP_API_URL=http://localhost:5000
    ```

### Running the Application

1.  **Start the Backend Server:**
    From the `server` directory:
    ```sh
    npm start
    ```
    The server will be running on `http://localhost:5000`.

2.  **Start the Frontend Development Server:**
    From the `client` directory:
    ```sh
    npm start
    ```
    The application will open in your browser at `http://localhost:3000`.

## 📂 Project Structure

```
Blogging-Platform/
├── client/         # React frontend
│   ├── public/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── redux/
│       └── App.js
├── server/         # Node.js/Express backend
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   └── server.js
└── README.md
```

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1.  Fork the Project
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the Branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request


