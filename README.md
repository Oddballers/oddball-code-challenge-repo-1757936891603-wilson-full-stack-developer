# oddball-code-challenge-repo-1757936891603-wilson-full-stack-developer

# Coding Challenge

## Problem Description
Sarah, for the Full Stack Developer position, you are tasked with building a RESTful API that includes user authentication and integrates with a database. This challenge will test your abilities in back-end API development, database design, and front-end integration using React.

## Requirements
1. Create a RESTful API that supports the following endpoints:
   - `POST /api/users/register`: Register a new user with a username and password.
   - `POST /api/users/login`: Authenticate a user and return a JWT token.
   - `GET /api/users/profile`: Retrieve the authenticated user's profile information.
2. Implement JWT-based authentication for secure access to the API.
3. Use PostgreSQL for the database to store user information.
4. Include error handling for all endpoints.
5. Integrate a simple React front-end to consume the API and display user information.

## Technical Specifications  
- Use Node.js with Express for the back-end.
- Use PostgreSQL for the database.
- Use React for the front-end.
- Ensure that security best practices, such as password hashing and input validation, are followed.
- The challenge should be completable in 90 minutes.

## Starter Files

### File 1: `server.js`
```javascript
const express = require('express');
const bodyParser = require('body-parser');
const jwt = require('jsonwebtoken');
const bcrypt = require('bcrypt');
const { Pool } = require('pg');

const app = express();
const port = 3000;

app.use(bodyParser.json());

const pool = new Pool({
  user: 'postgres',
  host: 'localhost',
  database: 'users_db',
  password: 'password',
  port: 5432,
});

// User Registration
app.post('/api/users/register', async (req, res) => {
  const { username, password } = req.body;
  const hashedPassword = await bcrypt.hash(password, 10);
  const result = await pool.query('INSERT INTO users (username, password) VALUES ($1, $2) RETURNING id', [username, hashedPassword]);
  res.status(201).json({ userId: result.rows[0].id });
});

// User Login
app.post('/api/users/login', async (req, res) => {
  const { username, password } = req.body;
  const result = await pool.query('SELECT * FROM users WHERE username = $1', [username]);
  const user = result.rows[0];

  if (user && await bcrypt.compare(password, user.password)) {
    const token = jwt.sign({ id: user.id }, 'secret', { expiresIn: '1h' });
    res.json({ token });
  } else {
    res.status(401).json({ message: 'Invalid credentials' });
  }
});

// Get User Profile
app.get('/api/users/profile', authenticateToken, async (req, res) => {
  const result = await pool.query('SELECT * FROM users WHERE id = $1', [req.user.id]);
  res.json(result.rows[0]);
});

// Middleware to authenticate token
function authenticateToken(req, res, next) {
  const token = req.headers['authorization'];
  if (!token) return res.sendStatus(401);
  jwt.verify(token, 'secret', (err, user) => {
    if (err) return res.sendStatus(403);
    req.user = user;
    next();
  });
}

app.listen(port, () => {
  console.log(`Server running on http://localhost:${port}`);
});
```

### File 2: `client/src/App.js`
```javascript
import React, { useState } from 'react';
import axios from 'axios';

function App() {
  const [username, setUsername] = useState('');
  const [password, setPassword] = useState('');
  const [token, setToken] = useState(null);
  const [profile, setProfile] = useState(null);

  const register = async () => {
    await axios.post('/api/users/register', { username, password });
  };

  const login = async () => {
    const response = await axios.post('/api/users/login', { username, password });
    setToken(response.data.token);
  };

  const getProfile = async () => {
    const response = await axios.get('/api/users/profile', { headers: { Authorization: token } });
    setProfile(response.data);
  };

  return (
    <div>
      <h1>User Authentication</h1>
      <input type="text" value={username} onChange={(e) => setUsername(e.target.value)} placeholder="Username" />
      <input type="password" value={password} onChange={(e) => setPassword(e.target.value)} placeholder="Password" />
      <button onClick={register}>Register</button>
      <button onClick={login}>Login</button>
      <button onClick={getProfile}>Get Profile</button>
      {profile && <div><h2>Profile Info:</h2><p>{JSON.stringify(profile)}</p></div>}
    </div>
  );
}

export default App;
```

### File 3: `database.sql`
```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(100) NOT NULL
);
```

## Sample Data (if applicable)
You can use the following sample data to register users:
```plaintext
username,password
john_doe,securepassword123
jane_doe,anothersecurepassword456
```

## Evaluation Criteria
- Correctness of the API implementation.
- Proper use of JWT authentication and error handling.
- Database design and integration.
- Front-end functionality and integration with the API.
- Security practices, such as password hashing.

## Submission Instructions
Please submit the completed challenge in a ZIP file format, including all source code files and any necessary documentation. Make sure to include instructions on how to run your code.