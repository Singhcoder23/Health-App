**Wellness App**
A modern wellness platform where users can create, edit, publish, and perform wellness sessions—including yoga, meditation, and breathing routines. Backend runs on Render, frontend on Vercel.

**Live Demo** 
Frontend: https://healthwellness-session-platform.vercel.app/

Backend API: https://health-app-backend-8pci.onrender.com/api

**Setup Instructions** 
**Backend (Render Deployment)** 
Clone the Backend Repository:

bash git clone https://github.com/YOUR_USERNAME/YOUR_BACKEND_REPO.git cd YOUR_BACKEND_REPO Install Dependencies:

bash npm install Configure Environment Variables:

Create a .env file locally:

text MONGODB_URI=your_mongo_connection_uri JWT_SECRET=your_jwt_secret Do not commit .env—set variables in the Render dashboard.

**Test Locally:**

bash npm start Visit http://localhost:5000

**Deploy to Render:**

Go to https://render.com and sign up/log in.

Create New Web Service → connect your repo.

Set Build Command: npm install

Set Start Command: npm start

Add environment variables in the Render dashboard (as above).

Deploy; your API will be at https://your-backend.onrender.com/api.

**Frontend (Vercel Deployment)** 
Clone or Organize Your Frontend Source:

Ensure all static files (dashboard.html, dashboard.js, CSS, etc.) and demo JSON files reside in /public/.

Update API Base URL: In all JS files (e.g., dashboard.js, workout.js), set:

js const API_BASE = "https://your-backend.onrender.com/api"; Push to GitHub:

bash git init git add . git commit -m "Initial commit" git remote add origin https://github.com/YOUR_USERNAME/YOUR_FRONTEND_REPO.git git branch -M main git push -u origin main Deploy on Vercel:

Go to https://vercel.com

"Add New Project" → import your GitHub repo.

Set the "Root Directory" to public (if you use /public for your HTML).

Click "Deploy".

Access your frontend at https://your-frontend.vercel.app.

**API Documentation Method Route Description Auth?** 
Request Body Response POST /api/auth/register Register new user No { email, password } { token, user } POST /api/auth/login Login No { email, password } { token, user } GET /api/sessions All published sessions No N/A [session] GET /api/my-sessions Get user's sessions Yes Auth: Bearer token [session] GET /api/my-sessions/:id Get one user session by ID Yes Auth: Bearer token session POST /api/my-sessions/save-draft Save/new/modify session as draft Yes { _id?, title, tags[], json_file_url, content } Updated session POST /api/my-sessions/publish Publish a session Yes { _id?, title, tags[], json_file_url, content } Published session

Frontend Structure index.html — Landing/welcome page.

login.html, register.html — Auth pages for users.

dashboard.html — Main dashboard for sessions.

dashboard.js, dashboard.css — Dashboard logic and styles.

workout.html, workout.js — Page and logic to fetch and show workout activities.

Demo JSON files (e.g., morning-flow.json).

Environment Variables Backend: Set the following in your .env (for local dev) and Render dashboard (for production):

MONGODB_URI — MongoDB connection string

JWT_SECRET — secret for JWT

Frontend: Only the API_BASE constant points to your live backend—no secrets exposed.

**Security Notes JWT token required for all private session endpoints.**

Token saved in browser localStorage.

Backend must have CORS enabled for frontend deployment domain.

No sensitive secrets in frontend code.

Contributing & Support Open issues and pull requests on the GitHub repo

**Contact:** sujalmsingh44@gmail.com

Thank you for using the Wellness App! Enhance your wellness journey today.
