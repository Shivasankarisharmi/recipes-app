# Recipes App API

A REST API for managing recipes built with Node.js, Express.js, and MongoDB.

## Tech Stack
- Node.js
- Express.js
- MongoDB (Mongoose)

## How to Run Locally

1. Clone the repository
2. Run `npm install`
3. Create a `.env` file and add:
   - PORT=5000
   - MONGO_URI=your_mongodb_connection_string
4. Run `npm run dev`
5. Server runs at `http://localhost:5000`

## API Endpoints

| Method | URL | Description |
|--------|-----|-------------|
| POST   | /api/recipes | Create a new recipe |
| GET    | /api/recipes | Get all recipes |
| GET    | /api/recipes/:id | Get recipe by ID |
| PUT    | /api/recipes/:id | Update recipe by ID |
| DELETE | /api/recipes/:id | Delete recipe by ID |

## Sample Request Body (POST / PUT)
```json
{
  "title": "Pasta Carbonara",
  "ingredients": ["pasta", "eggs", "cheese", "bacon"],
  "instructions": "Boil pasta. Fry bacon. Mix eggs and cheese. Combine all.",
  "cookingTime": 20,
  "category": "Italian"
}
```

## Error Handling
- 400 Bad Request — missing required fields
- 404 Not Found — recipe ID does not exist
- 500 Internal Server Error — server side error