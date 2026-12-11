# Movie Management API

## 1. Project Overview

The Movie Management API is a RESTful API developed using Node.js, Express.js, and Firebase Firestore. It allows users to manage movie information, genres, directors, actors, movie-actor relationships, and reviews.

The API uses Firebase Authentication to protect its endpoints. Users must log in and provide a valid Firebase ID token before accessing the protected resources.

### Technologies Used

- Node.js
- Express.js
- Firebase Admin SDK
- Firebase Firestore
- Firebase Authentication
- Postman

---

## 2. Installation and Setup

### Prerequisites

Make sure you have installed:

- Node.js
- Visual Studio Code
- Postman
- A Firebase project

### Installation

1. Clone or download the project repository.
2. Open the project folder in Visual Studio Code.
3. Open the terminal.
4. Install the required dependencies:

```bash
npm install
```

5. Configure your Firebase Admin SDK service account.
6. Make sure your Firebase Authentication and Firestore are properly configured.
7. Start the server using your configured start command. For example:

```bash
node server.js
```

### Base URL

For local development:

```text
http://localhost:3000
```

---

## 3. Authentication

The API uses Firebase Authentication to verify users before allowing access to the API endpoints.

### 3.1 Login

**Method:** `POST`

**Endpoint:**

```text
https://identitytoolkit.googleapis.com/v1/accounts:signInWithPassword?key=YOUR_FIREBASE_API_KEY
```

**Request Body:**

```json
{
  "email": "user@example.com",
  "password": "yourpassword",
  "returnSecureToken": true
}
```

**Example Successful Response:**

```json
{
  "kind": "identitytoolkit#VerifyPasswordResponse",
  "localId": "firebase-user-id",
  "email": "user@example.com",
  "idToken": "YOUR_FIREBASE_ID_TOKEN",
  "refreshToken": "YOUR_FIREBASE_REFRESH_TOKEN",
  "expiresIn": "3600"
}
```

Copy the `idToken` from the response.

### 3.2 Using the Authentication Token

All protected API endpoints require a valid Firebase ID token.

In Postman:

1. Open the request.
2. Select the **Authorization** tab.
3. Set the authentication type to **Bearer Token**.
4. Paste your Firebase ID token into the token field.

Example:

```text
Authorization: Bearer YOUR_FIREBASE_ID_TOKEN
```

### 3.3 Refresh Token

Firebase ID tokens expire. You can request a new ID token using your refresh token.

**Method:** `POST`

**Endpoint:**

```text
https://securetoken.googleapis.com/v1/token?key=YOUR_FIREBASE_API_KEY
```

**Body Type:** x-www-form-urlencoded

| Key | Value |
|---|---|
| grant_type | refresh_token |
| refresh_token | YOUR_FIREBASE_REFRESH_TOKEN |

### 3.4 Logout

**Method:** `POST`

**Endpoint:**

```text
http://localhost:3000/api/auth/logout
```

**Authorization:** Bearer Token

**Example Successful Response:**

```json
{
  "message": "Successfully logged out."
}
```

The logout endpoint revokes the user's refresh tokens. This affects the user's other sessions as well.

---

## 4. API Endpoints

All endpoints below require Firebase authentication.

The API supports the following operations:

| HTTP Method | Operation | Description |
|---|---|---|
| GET | Read All | Retrieves all records |
| GET | Read by ID | Retrieves a specific record |
| POST | Create | Adds a new record |
| PUT | Update | Updates an existing record |
| DELETE | Delete | Removes a record |

The examples use `1` as a sample document ID. Replace it with the actual ID when testing.

---

# 5. Movies

The Movies collection stores information about movies, including their titles, descriptions, release years, genres, directors, duration, ratings, Oscar status, and poster URLs.

### Movie Fields

| Field | Data Type | Description |
|---|---|---|
| movieId | Number | Unique movie ID |
| title | String | Movie title |
| description | String | Movie description |
| releaseYear | Number | Year the movie was released |
| genreId | Number | Associated genre ID |
| directorId | Number | Associated director ID |
| duration | Number | Movie duration |
| rating | Number | Movie rating |
| receivedOscar | Boolean | Whether the movie received an Oscar |
| posterURL | String | Movie poster URL |

### 5.1 Get All Movies

**Method:** `GET`

```text
http://localhost:3000/api/movies
```

**Example Response:**

```json
[
  {
    "movieId": 1,
    "title": "Inception",
    "description": "A thief enters people's dreams.",
    "releaseYear": 2010,
    "genreId": 1,
    "directorId": 1,
    "duration": 148,
    "rating": 8.8,
    "receivedOscar": true,
    "posterURL": "https://example.com/inception.jpg"
  }
]
```

### 5.2 Get Movie by ID

**Method:** `GET`

```text
http://localhost:3000/api/movies/1
```

Retrieves the movie with the specified ID.

### 5.3 Create Movie

**Method:** `POST`

```text
http://localhost:3000/api/movies
```

**Request Body:**

```json
{
  "title": "Interstellar",
  "description": "A team travels through space to find a new home for humanity.",
  "releaseYear": 2014,
  "genreId": 2,
  "directorId": 1,
  "duration": 169,
  "rating": 8.7,
  "receivedOscar": true,
  "posterURL": "https://example.com/interstellar.jpg"
}
```

The movie ID is generated by the API.

### 5.4 Update Movie

**Method:** `PUT`

```text
http://localhost:3000/api/movies/1
```

**Request Body:**

```json
{
  "title": "Inception Updated",
  "description": "An updated movie description.",
  "releaseYear": 2010,
  "genreId": 1,
  "directorId": 1,
  "duration": 148,
  "rating": 9.0,
  "receivedOscar": true,
  "posterURL": "https://example.com/updated-inception.jpg"
}
```

### 5.5 Delete Movie

**Method:** `DELETE`

```text
http://localhost:3000/api/movies/1
```

Deletes the movie with the specified ID.

---

# 6. Genres

The Genres collection stores movie categories and their descriptions.

### Genre Fields

| Field | Data Type | Description |
|---|---|---|
| genreId | Number | Unique genre ID |
| genreName | String | Genre name |
| description | String | Genre description |

### 6.1 Get All Genres

**Method:** `GET`

```text
http://localhost:3000/api/genres
```

### 6.2 Get Genre by ID

**Method:** `GET`

```text
http://localhost:3000/api/genres/1
```

### 6.3 Create Genre

**Method:** `POST`

```text
http://localhost:3000/api/genres
```

**Request Body:**

```json
{
  "genreName": "Science Fiction",
  "description": "Movies involving futuristic technology, space, and scientific concepts."
}
```

The genre ID is generated by the API.

### 6.4 Update Genre

**Method:** `PUT`

```text
http://localhost:3000/api/genres/1
```

**Request Body:**

```json
{
  "genreName": "Action",
  "description": "Movies featuring exciting sequences and physical activities."
}
```

### 6.5 Delete Genre

**Method:** `DELETE`

```text
http://localhost:3000/api/genres/1
```

A genre that is still referenced by movies may not be deleted.

---

# 7. Directors

The Directors collection stores information about movie directors.

### Director Fields

| Field | Data Type | Description |
|---|---|---|
| directorId | Number | Unique director ID |
| firstName | String | Director's first name |
| lastName | String | Director's last name |
| nationality | String | Director's nationality |
| birthyear | Number | Director's birth year |

### 7.1 Get All Directors

**Method:** `GET`

```text
http://localhost:3000/api/directors
```

### 7.2 Get Director by ID

**Method:** `GET`

```text
http://localhost:3000/api/directors/1
```

### 7.3 Create Director

**Method:** `POST`

```text
http://localhost:3000/api/directors
```

**Request Body:**

```json
{
  "firstName": "Christopher",
  "lastName": "Nolan",
  "nationality": "British-American",
  "birthyear": 1970
}
```

The director ID is generated by the API.

### 7.4 Update Director

**Method:** `PUT`

```text
http://localhost:3000/api/directors/1
```

**Request Body:**

```json
{
  "firstName": "Christopher",
  "lastName": "Nolan",
  "nationality": "British-American",
  "birthyear": 1970
}
```

### 7.5 Delete Director

**Method:** `DELETE`

```text
http://localhost:3000/api/directors/1
```

A director that is still referenced by movies may not be deleted.

---

# 8. Actors

The Actors collection stores information about actors who appear in movies.

### Actor Fields

| Field | Data Type | Description |
|---|---|---|
| actorId | Number | Unique actor ID |
| firstName | String | Actor's first name |
| lastName | String | Actor's last name |
| nationality | String | Actor's nationality |
| birthyear | Number | Actor's birth year |

### 8.1 Get All Actors

**Method:** `GET`

```text
http://localhost:3000/api/actors
```

### 8.2 Get Actor by ID

**Method:** `GET`

```text
http://localhost:3000/api/actors/1
```

### 8.3 Create Actor

**Method:** `POST`

```text
http://localhost:3000/api/actors
```

**Request Body:**

```json
{
  "firstName": "Leonardo",
  "lastName": "DiCaprio",
  "nationality": "American",
  "birthyear": 1974
}
```

The actor ID is generated by the API.

### 8.4 Update Actor

**Method:** `PUT`

```text
http://localhost:3000/api/actors/1
```

**Request Body:**

```json
{
  "firstName": "Leonardo",
  "lastName": "DiCaprio",
  "nationality": "American",
  "birthyear": 1974
}
```

### 8.5 Delete Actor

**Method:** `DELETE`

```text
http://localhost:3000/api/actors/1
```

An actor that is still referenced by movie-actor records may not be deleted.

---

# 9. Movie Actors

The Movie Actors collection connects movies and actors. It represents the many-to-many relationship between movies and actors.

A movie can have multiple actors, and an actor can appear in multiple movies.

### Movie Actor Fields

| Field | Data Type | Description |
|---|---|---|
| movieActorId | Number | Unique relationship ID |
| movieId | Number | Associated movie ID |
| actorId | Number | Associated actor ID |
| characterName | String | Character played by the actor |

### 9.1 Get All Movie Actors

**Method:** `GET`

```text
http://localhost:3000/api/movieActors
```

### 9.2 Get Movie Actor by ID

**Method:** `GET`

```text
http://localhost:3000/api/movieActors/1
```

### 9.3 Create Movie Actor

**Method:** `POST`

```text
http://localhost:3000/api/movieActors
```

**Request Body:**

```json
{
  "movieId": 1,
  "actorId": 1,
  "characterName": "Dom Cobb"
}
```

The movieActor ID is generated by the API.

### 9.4 Update Movie Actor

**Method:** `PUT`

```text
http://localhost:3000/api/movieActors/1
```

**Request Body:**

```json
{
  "movieId": 1,
  "actorId": 1,
  "characterName": "Dominick Cobb"
}
```

### 9.5 Delete Movie Actor

**Method:** `DELETE`

```text
http://localhost:3000/api/movieActors/1
```

---

# 10. Reviews

The Reviews collection stores reviews submitted for movies.

### Review Fields

| Field | Data Type | Description |
|---|---|---|
| reviewId | Number | Unique review ID |
| movieId | Number | Associated movie ID |
| reviewerName | String | Name of the reviewer |
| rating | Number | Review rating |
| comment | String | Review comment |
| reviewDate | String | Date of the review |

### 10.1 Get All Reviews

**Method:** `GET`

```text
http://localhost:3000/api/reviews
```

### 10.2 Get Review by ID

**Method:** `GET`

```text
http://localhost:3000/api/reviews/1
```

### 10.3 Create Review

**Method:** `POST`

```text
http://localhost:3000/api/reviews
```

**Request Body:**

```json
{
  "movieId": 1,
  "reviewerName": "John Doe",
  "rating": 9,
  "comment": "An excellent movie with an interesting story.",
  "reviewDate": "2026-12-11"
}
```

The review ID is generated by the API. If `reviewDate` is omitted, the API may assign a default date.

### 10.4 Update Review

**Method:** `PUT`

```text
http://localhost:3000/api/reviews/1
```

**Request Body:**

```json
{
  "movieId": 1,
  "reviewerName": "John Doe",
  "rating": 10,
  "comment": "An outstanding movie!",
  "reviewDate": "2026-12-11"
}
```

### 10.5 Delete Review

**Method:** `DELETE`

```text
http://localhost:3000/api/reviews/1
```

---

# 11. HTTP Status Codes

The API uses HTTP status codes to indicate the result of each request.

| Status Code | Meaning | Description |
|---|---|---|
| 200 | OK | Request completed successfully |
| 201 | Created | New record created successfully |
| 400 | Bad Request | Invalid request data or validation error |
| 401 | Unauthorized | Missing, invalid, or expired authentication token |
| 404 | Not Found | Requested record does not exist |
| 500 | Internal Server Error | Unexpected server-side error |

---

# 12. Important Notes

1. Firebase Authentication is required before accessing protected API endpoints.
2. Include a valid Firebase ID token in the Bearer Token authorization header.
3. Numeric document IDs are generated by the API.
4. Do not manually provide IDs when creating new records unless the API specifically requires them.
5. Movies must reference existing genres and directors.
6. Movie-actor records must reference existing movies and actors.
7. Reviews must reference existing movies.
8. Genres and directors that are referenced by movies may not be deleted.
9. Actors that are referenced by movie-actor records may not be deleted.
10. Keep Firebase service account credentials private.

---

# 13. Project Structure

The project follows an organized structure similar to the following:

```text
Movie-Management-API/
│
├── configuration/
│   └── firebaseConfig.js
│
├── controllers/
│   ├── movieController.js
│   ├── genreController.js
│   ├── directorController.js
│   ├── actorController.js
│   ├── movieActorController.js
│   ├── reviewController.js
│   └── authController.js
│
├── middleware/
│   └── authMiddleware.js
│
├── routes/
│   ├── movieRoutes.js
│   ├── genreRoutes.js
│   ├── directorRoutes.js
│   ├── actorRoutes.js
│   ├── movieActorRoutes.js
│   ├── reviewRoutes.js
│   └── authRoutes.js
│
├── .gitignore
├── package.json
├── package-lock.json
├── server.js
└── README.md
```

---

# 14. Conclusion

The Movie Management API provides CRUD functionality for managing movies and their related information using Express.js and Firebase Firestore.

Firebase Authentication protects the API endpoints, while the controllers and routes handle the different operations for each collection.

The API can be tested using Postman by sending HTTP requests with the appropriate endpoint, request body, and authentication token.
