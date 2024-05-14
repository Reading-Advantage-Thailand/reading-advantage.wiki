This document provides an overview and detailed description of the API endpoints available in the Reading Advantage project.

## Table of Contents
1. [Articles API](#articles-api)
2. [Authentication API](#authentication-api)
3. [Classroom API](#classroom-api)
4. [Level Test API](#level-test-api)
5. [Student Progress API](#student-progress-api)
6. [Flash Card API](#flash-card-api)
7. [Users API](#users-api)
8. [Version 1 API](#version-1-api)

## Articles API
**Endpoint:** `/api/articles`

- **Description:** Manages articles used in the application.
- **Methods:**
  - `GET`: Retrieves a list of articles.
  - `POST`: Creates a new article.
- **Request Parameters:**
  - `GET`:
    - `id` (optional): The ID of a specific article to retrieve.
  - `POST`:
    - `title` (required): Title of the article.
    - `content` (required): Content of the article.
- **Response:**
  - `GET`: Returns a list of articles or a specific article if `id` is provided.
  - `POST`: Returns the created article.

## Authentication API
**Endpoint:** `/api/auth/[...nextauth]`

- **Description:** Handles user authentication.
- **Methods:**
  - `POST`: Authenticates a user.
- **Request Parameters:**
  - `POST`:
    - `username` (required): The username of the user.
    - `password` (required): The password of the user.
- **Response:**
  - `POST`: Returns authentication status and user details.

## Classroom API
**Endpoint:** `/api/classroom`

- **Description:** Manages classroom-related operations.
- **Methods:**
  - `GET`: Retrieves classroom details.
  - `POST`: Creates a new classroom.
- **Request Parameters:**
  - `GET`: No parameters.
  - `POST`:
    - `name` (required): The name of the classroom.
    - `description` (optional): A description of the classroom.
- **Response:**
  - `GET`: Returns classroom details.
  - `POST`: Returns the created classroom.

## Level Test API
**Endpoint:** `/api/level-test`

- **Description:** Manages level tests for students.
- **Methods:**
  - `GET`: Retrieves a list of level tests.
  - `POST`: Creates a new level test.
- **Request Parameters:**
  - `GET`: No parameters.
  - `POST`:
    - `title` (required): Title of the level test.
    - `questions` (required): A list of questions for the test.
- **Response:**
  - `GET`: Returns a list of level tests.
  - `POST`: Returns the created level test.

## Student Progress API
**Endpoint:** `/api/students/[studentId]/progress-article-record`

- **Description:** Manages progress records of articles for a student.
- **Methods:**
  - `GET`: Retrieves progress records for a specific student.
  - `POST`: Updates progress records for a student.
- **Request Parameters:**
  - `GET`: No parameters.
  - `POST`:
    - `articleId` (required): The ID of the article.
    - `progress` (required): The progress made by the student.
- **Response:**
  - `GET`: Returns progress records.
  - `POST`: Returns the updated progress record.

## Flash Card API
**Endpoint:** `/api/ts-fsrs-test/[userId]/flash-card`

- **Description:** Manages flashcards for users.
- **Methods:**
  - `GET`: Retrieves flashcards for a specific user.
  - `POST`: Creates or updates flashcards.
- **Request Parameters:**
  - `GET`: No parameters.
  - `POST`:
    - `term` (required): The term on the flashcard.
    - `definition` (required): The definition of the term.
- **Response:**
  - `GET`: Returns flashcards.
  - `POST`: Returns the created or updated flashcard.

## Users API
**Endpoint:** `/api/users/[userId]`

- **Description:** Manages user information.
- **Methods:**
  - `GET`: Retrieves user information.
  - `PUT`: Updates user information.
- **Request Parameters:**
  - `GET`: No parameters.
  - `PUT`:
    - `username` (required): The username of the user.
    - `email` (required): The email of the user.
- **Response:**
  - `GET`: Returns user information.
  - `PUT`: Returns the updated user information.

## Version 1 API
**Endpoint:** `/api/v1`

- **Description:** General version 1 API endpoints.
- **Methods:** Varied based on specific sub-endpoints.

For more details, visit the [Reading Advantage GitHub repository](https://github.com/bodangren/reading-advantage/tree/main/web/app/api).