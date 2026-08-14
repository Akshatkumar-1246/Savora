# SAVORA

A food video sharing app. Food partners can upload short videos of their dishes, and users can browse, like, and save videos in a reel-style feed.

## What this project has

- A backend built with Node.js, Express, and MongoDB
- A frontend built with React and Vite
- Two types of accounts: normal users and food partners
- Video uploads handled through ImageKit

## Project structure

```
project/
├── backend/
└── frontend/
```

## Backend setup

1. Go into the backend folder

```
cd backend
```

2. Install dependencies

```
npm install
```

3. Create a `.env` file in the backend folder. Use `.env.example` as a reference and fill in your own values for:

- MONGODB_URI
- JWT_SECRET
- IMAGEKIT_PUBLIC_KEY
- IMAGEKIT_PRIVATE_KEY
- IMAGEKIT_URL_ENDPOINT

4. Start the server

```
node server.js
```

The backend will run on `http://localhost:3000`.

## Frontend setup

1. Go into the frontend folder

```
cd frontend
```

2. Install dependencies

```
npm install
```

3. Start the app

```
npm run dev
```

The frontend will run on `http://localhost:5173`.

## How to use the app

1. Register a food partner account at `/food-partner/register`
2. Log in as the food partner and upload a food video at `/create-food`
3. Register a normal user account at `/user/register`
4. Log in as the user and go to the home page to see the video feed
5. Users can like and save videos, and visit a food partner's profile page

## Notes

- The backend must be running before the frontend, since the frontend makes API calls to it.
- Both the user and food partner login use cookies, so keep this in mind if testing both accounts at the same time. Using two separate browser windows (one normal, one private/incognito) avoids cookie conflicts.
- Make sure MongoDB is running and reachable through the connection string in your `.env` file.
