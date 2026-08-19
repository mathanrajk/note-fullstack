# 📝 Notes App

A simple, full-stack notes application for creating, editing, viewing, 
and deleting notes.

## Features
- Create new notes with a title and message
- View all notes
- Edit existing notes
- Delete notes
- Type-safe API layer built with TypeScript and Axios

## Tech Stack
- **Frontend:** React, TypeScript, Axios
- **Backend:** Node.js / Express (REST API)
- **Database:** MongoDB (via Mongoose)

## API Endpoints
| Method | Endpoint          | Description        |
|--------|-------------------|---------------------|
| GET    | `/note`           | Get all notes       |
| POST   | `/note/create`    | Create a new note    |
| PATCH  | `/note/:id`       | Update a note        |
| DELETE | `/note/:id`       | Delete a note        |

## Getting Started
1. Clone the repo
2. Install dependencies: `npm install`
3. Set up your `.env` with `NEXT_PUBLIC_API_URL` (or your backend URL)
4. Run the dev server: `npm run dev`
