# Movie Reviews Application

This project contains two main parts:  
- **Backend**: Spring Boot REST API connected to MongoDB  
- **Frontend**: React application created with Create React App (CRA)

---

## Features

- Browse movies fetched from MongoDB database  
- View trailers, reviews, and details of each movie  
- Fully integrated React & Spring Boot applications  
- Local development via proxy with automatic API request forwarding  

---

## Prerequisites

- Java 11 or later  
- Node.js 14 or later (with npm)  
- MongoDB Atlas cluster or local MongoDB instance  

---

## Backend Setup (Spring Boot)

1. Configure MongoDB connection in `src/main/resources/application.properties`:
      spring.data.mongodb.uri=mongodb+srv://<USER>:<PASSWORD>@cluster0.mongodb.net/movie-api-db
spring.data.mongodb.database=movie-api-db


2. Do **not** commit real MongoDB credentials to GitHub. Use placeholders or environment variables. Protect secrets with `.gitignore`.

3. Run the backend:

Backend will start on `http://localhost:8080`.

---

## Frontend Setup (React)

1. Add proxy in `package.json`: "proxy": "http://localhost:8080"

2. Ensure `.gitignore` excludes `node_modules` and `.env`.

3. Install dependencies and start frontend:npm install
npm start

Frontend runs at `http://localhost:3000`.

---

## Running the Application

- Backend REST API runs on port `8080` and serves movie data from MongoDB.  
- React frontend runs on port `3000`, uses proxy to connect to backend API.

---

## Security Note

- Never push MongoDB credentials to public GitHub repos.  
- Use `.env` or `application.properties` files excluded via `.gitignore` to store secrets.

---

## Contributing

- Pull requests are welcome.  
- Ensure sensitive info is NOT included in commits.

---

## License

MIT License

