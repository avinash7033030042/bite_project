# Bite AI Nutrition

A modern website built with React for the frontend and Express for the backend.

## What it does

- Upload a meal image or type a meal description.
- The frontend sends requests to a backend API.
- The backend returns calories, protein, and fat estimates without any database.

## Files

- `package.json` - dependencies and scripts
- `backend/server.js` - Express backend API
- `backend/.env.example` - API key example
- `frontend/index.html` - React root HTML
- `frontend/vite.config.js` - Vite configuration for React dev server
- `frontend/src/main.jsx` - React app entry point
- `frontend/src/App.jsx` - main React application
- `frontend/src/index.css` - website styles

## Run locally

1. Install Node.js 18+.
2. Open a terminal in `c:\Users\hp\Documents\project pep`.
3. Copy `.env.example` to `.env` in the project root and add your API key:

```bash
copy .env.example .env
```

4. Edit `.env` in the project root and set:

```text
NUTRITION_API_URL=https://api.your-provider.com/nutrition
NUTRITION_API_KEY=YOUR_API_KEY_HERE
```

> Important: Use a real nutrition API endpoint, not a general AI or Google Gemini URL. The backend needs a nutrition service that returns calories, protein, and fat values.

5. Install dependencies and start the app:

```bash
npm install
npm run dev
```

6. Open:

```text
http://localhost:5173
```

## Notes

- The backend API supports:
  - `GET /api/nutrition?meal=...`
  - `POST /api/nutrition` with form-data image upload
- If `NUTRITION_API_URL` and `NUTRITION_API_KEY` are set, the backend will call your external nutrition API.
- If the API key is not configured, the server falls back to the built-in mock nutrition response.
- For production, build the frontend with `npm run build` and serve the `dist` folder with `npm start`.
