# BuzzTalk Chat Application

## Local Development Setup

1] Create a .env file for enviroment Variable
and paste env variable
->
for Server Folder
PORT=8787
JWT_KEY="SUPERMAN"
ORIGIN="http://localhost:5173"
MONGODB_URL="mongodb://127.0.0.1:27017/BuzzTalk"

->
for Frontend Folder

SERVER_URL="http://localhost:8787"

## Deployment

### Frontend (Netlify)

The frontend is configured for deployment on Netlify. You can connect your repository to Netlify and it will build and deploy the `frontend` directory automatically using the `netlify.toml` file.

### Backend

The backend needs to be deployed separately on a service like Heroku, Render, or any other Node.js hosting provider.

### Environment Variables for Production

**Backend:**

When you deploy your backend, you will need to set the following environment variables in your hosting provider's settings:

- `MONGODB_URL`: Your production MongoDB connection string.
- `PORT`: The port your server will run on (this is often set automatically by the provider).
- `JWT_KEY`: A strong, secret key for signing JWTs.
- `ORIGIN`: The URL of your deployed frontend (e.g., `https://your-app-name.netlify.app`).

**Frontend:**

In your Netlify settings, you will need to set the following environment variable:

- `VITE_APP_SERVER_URL`: The URL of your deployed backend (e.g., `https://your-backend-api.herokuapp.com`). Note: for Vite to expose environment variables to the client, they must be prefixed with `VITE_APP_`. You will need to update your frontend code to use `import.meta.env.VITE_APP_SERVER_URL`.
