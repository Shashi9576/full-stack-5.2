# Student Management System (MVC + MongoDB + Mongoose)

## Description
A Node.js application built using the Model-View-Controller (MVC) pattern to perform CRUD operations on student data stored in MongoDB.

## Project Structure
- **models/** → Mongoose schema for Student
- **controllers/** → CRUD logic
- **routes/** → Defines API endpoints
- **app.js** → Entry point

## Setup
1. Install dependencies:
   ```bash
   npm install
   ```
2. Start MongoDB locally or set a MongoDB URI in `.env`.
3. Run the app:
   ```bash
   npm start
   ```
4. Test using Postman:
   - `GET /students`
   - `POST /students`
   - `GET /students/:id`
   - `PUT /students/:id`
   - `DELETE /students/:id`

## Example Request
```json
{
  "name": "David Miller",
  "age": 22,
  "course": "Electrical Engineering"
}
```
