# 🎲 Turnwise Tycoon – Multiplayer Monopoly Strategy Web Game

## 📖 Project Description

**Turnwise Tycoon** is a full-stack multiplayer web-based strategy board game inspired by the classic Monopoly game. The project is developed using **HTML, CSS, JavaScript, Node.js, Express.js, and MongoDB Atlas**, combining property trading, interactive mini-games, and real-time game mechanics into a single engaging application.

The game follows a client-server architecture where the frontend provides an interactive gaming experience, while the backend handles authentication, player management, leaderboard updates, and database operations. MongoDB Atlas is used to securely store user accounts, game progress, and leaderboard data.

Players compete by purchasing properties, upgrading them, collecting rent, participating in mini-games, and strategically managing their money to become the wealthiest player.

---

# 🎮 Features

## 👤 User Authentication

- User Registration
- Secure Login
- Password Encryption using bcrypt
- JWT Authentication
- Persistent User Sessions

---

## 🎲 Gameplay

- Monopoly-inspired board game
- Turn-based multiplayer gameplay
- Dice rolling mechanics
- Interactive player movement
- Start and Finish tiles
- Bonus and Penalty events

---

## 🏘️ Property Management

- Purchase available properties
- Upgrade owned properties
- Collect rent from opponents
- Property ownership tracking
- Dynamic property pricing

---

## 🎯 Mini Games

- Skill-based mini-games
- Multiple challenge levels
- Reward system
- Bonus earnings
- Interactive game events

---

## 💰 Economy System

- Player wallet management
- Property purchasing
- Rent transactions
- Bonus rewards
- Real-time money updates

---

## 🏆 Leaderboard

- Store player scores
- Rank players based on wealth
- Persistent leaderboard
- MongoDB data storage

---

## 💾 Save & Resume

- Save game progress
- Resume previous games
- Persistent player profiles
- MongoDB integration

---

# 🏗️ Project Structure

```text
TurnwiseTycoonWebGame/
│
├── assets/
│   └── sounds/
│
├── config/
│   └── db.js
│
├── css/
│   ├── game.css
│   └── style.css
│
├── data/
│   ├── board.json
│   └── leaderboard.json
│
├── js/
│   ├── board.js
│   ├── economy.js
│   ├── game.js
│   ├── main.js
│   ├── player.js
│   └── minigames/
│       ├── hotzone.js
│       └── maze.js
│
├── middleware/
│   └── auth.js
│
├── models/
│   ├── player.js
│   └── user.js
│
├── routes/
│   ├── auth.js
│   └── game.js
│
├── auth.js
├── game.html
├── index.html
├── leaderboard.html
├── login.html
├── register.html
├── server.js
├── user.js
├── package.json
└── README.md
```

---

# 🗄️ Database

The application uses **MongoDB Atlas** to store user and game data.

### Collections

- Users
- Players
- Leaderboard
- Game Progress

### Database Features

- User Authentication
- Secure Password Storage
- Player Statistics
- Leaderboard Persistence
- Save & Resume Functionality

---

# 🚀 Technologies Used

## Frontend

- HTML5
- CSS3
- JavaScript (ES6)

## Backend

- Node.js
- Express.js

## Database

- MongoDB Atlas
- Mongoose

## Authentication

- JSON Web Token (JWT)
- bcrypt.js

---

# 📦 Dependencies

- Express.js
- Mongoose
- MongoDB
- bcrypt.js
- JSON Web Token
- dotenv
- CORS

---

# 🚀 Getting Started

## Prerequisites

- Node.js
- npm
- MongoDB Atlas
- Visual Studio Code

---

## Clone Repository

```bash
git clone https://github.com/keerthana-m-18/TurnwiseTycoonWebGame.git

cd TurnwiseTycoonWebGame
```

---

## Install Dependencies

```bash
npm install
```

---

## Configure Environment Variables

Create a `.env` file in the project root.

```env
PORT=5000

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_secret_key
```

---

## Run the Project

Using Node.js

```bash
node server.js
```

or

```bash
npm start
```

Open your browser and visit

```
http://localhost:5000
```

---

# 🔐 Security

## Authentication

- JWT Authentication
- bcrypt Password Hashing
- Protected Routes
- Secure User Sessions

## Security Features

- Password Encryption
- Environment Variables
- Input Validation
- MongoDB Injection Protection

---

# 📊 Game Highlights

- 🎲 Monopoly-inspired gameplay
- 🏘️ Property buying and upgrading
- 🎯 Interactive mini-games
- 💰 Dynamic economy system
- 🏆 Persistent leaderboard
- 💾 Save & Resume functionality
- 🔒 Secure authentication
- ☁️ MongoDB Atlas integration
- 🌐 Full-stack web application

---

# 🛠️ Build Commands

Install dependencies

```bash
npm install
```

Run the server

```bash
npm start
```

Run directly

```bash
node server.js
```

---

# 🚀 Future Enhancements

- Four-player multiplayer mode
- Online real-time gameplay using WebSockets
- AI opponent mode
- More mini-games
- In-game chat
- Achievement system
- Background music and sound effects
- Mobile responsive design
- Cloud deployment

---

# 👩‍💻 Developer

**Meda Venkata Sri Lakshmi Keerthana**

**B.E. Computer Science & Engineering**  
Chaitanya Bharathi Institute of Technology (CBIT), Hyderabad

### Tech Stack

- HTML5
- CSS3
- JavaScript
- Node.js
- Express.js
- MongoDB Atlas

---

⭐ If you like this project, consider giving it a **Star** on GitHub!
