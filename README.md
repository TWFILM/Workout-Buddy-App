# Workout Buddy 🏋️‍♂️

A full-stack web application for tracking daily workouts. This project was developed to practice and demonstrate proficiency in the **MERN Stack** (MongoDB, Express, React, Node.js), following the "MERN Stack Crash Course" by **The Net Ninja**.

## ✨ Features

- **View Workouts:** Display a list of all logged exercises from the database.
- **Add New Workout:** Input form to record exercise name, load (kg), and repetitions.
- **Delete Workout:** Remove entries easily from the list.
- **State Management:** Utilizes React Context API for global state management.
- **Real-time Updates:** The UI updates instantly upon adding or deleting items without refreshing the page.

## 🛠️ Tech Stack

**Frontend:**
- React.js
- React Context API
- CSS Modules / Plain CSS

**Backend:**
- Node.js
- Express.js
- MongoDB (NoSQL Database)
- Mongoose (ODM)

## 🚀 Getting Started

To get a local copy up and running, follow these steps.

### Prerequisites
- Node.js installed
- A MongoDB Atlas account (or local MongoDB instance)

### Installation

1. **Clone the repository**
   ```bash
   git clone [https://github.com/TWFILM/Workout-Buddy-App.git](https://github.com/TWFILM/Workout-Buddy-App.git)
   cd Workout-Buddy-App
2. **Setup Backend (Server)**
   ```bash
   cd backend
   npm install
   ```
   Create a `.env` file in the `backend` directory and set the following environment variables:
   ```bash
   PORT=4000
   MONGO_URI=[your_mongodb_uri]
   ```
   Start the backend server:
   ```bash
   npm start
   ```
3. **Setup Frontend (Client)**
   ```bash
   cd frontend
   npm install
   ```
   Start the React application:
   ```bash
   npm start
   ```
   The app should now be running on [http://localhost:3000](http://localhost:3000) and the server on [http://localhost:4000](http://localhost:4000).

## 📝 Acknowledgments

Special thanks to [The Net Ninja](https://www.youtube.com/c/TheNetNinja) for the amazing MERN Stack Crash Course.
