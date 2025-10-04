# Go Movies CRUD API

## Description
A simple REST API built with **Go (Golang)** and **Gorilla Mux** for managing movies.  
It demonstrates basic CRUD operations (Create, Read, Update, Delete) using an in-memory slice — perfect for learning Go web development.

---

## Features
- Get all movies
- Get a single movie by ID
- Create a new movie
- Update an existing movie
- Delete a movie

---

## How to Run
1. Clone the repo:
   ```bash
   git clone https://github.com/your-username/go-movies-crud-api.git
   cd go-movies-crud-api

2. Install dependencies:
   go mod init go-movies-crud-api
   go get github.com/gorilla/mux

3. Run the server:
   go run main.go

4. Open API endpoints:
   GET http://localhost:8000/movies

   GET http://localhost:8000/movies/{id}

   POST http://localhost:8000/movies

   PUT http://localhost:8000/movies/{id}

   DELETE http://localhost:8000/movies/{id}


## Tech Stack

Go (net/http)

Gorilla Mux   


## Future Improvements
Add persistent storage (PostgreSQL / MongoDB)

Use UUID instead of random int IDs

Add middleware for logging & authentication