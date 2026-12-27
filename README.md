# YourHR

YourHR is a web app where a person builds a career profile in steps and keeps a resume with it. I built it with React, Express and Supabase.

## What you can do

- Sign up through a five step form: basic details, education, experience, projects and skills.
- Log in with email and password.
- See your profile on a dashboard.
- Edit your profile with the same step form.
- Upload a resume (PDF, DOC or DOCX) and open it from the dashboard.

## How it works

- `frontend/` is a React app built with Vite. It uses Formik and Yup for the forms and Bootstrap for layout.
- `backend/` is an Express API. It hashes passwords with bcrypt and issues a token (JWT) that lasts one day.
- The browser stores the token and sends it with each profile request.
- Supabase holds the data. Resume files go to Supabase Storage and are opened through a link that expires after 60 seconds.

API routes: `POST /api/auth/signup`, `POST /api/auth/login`, `GET` and `PUT /api/user/profile`, `POST /api/user/upload-resume`.

## Run it

You need Node.js and a Supabase project. The database setup is not in the repo, so create these yourself:

- Table `users`: `id`, `email`, `password`, `full_name`, `contact_info`, `education`, `experience`, `projects`
- Table `skills`: `id`, `user_id`, `skill`, `proficiency`
- Table `resumes`: `id`, `user_id`, `file_name`, `file_path`
- Storage bucket `resumes`

The database must generate each `id`. `contact_info`, `education`, `experience` and `projects` are JSON columns.

Put these in `backend/.env`: `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `JWT_SECRET` (any long secret of your own) and, if you want, `PORT`.

Put `VITE_API_URL` in `frontend/.env`. It is the address of the backend, ending in `/api`.

```bash
cd backend
npm install
npm start
```

```bash
cd frontend
npm install
npm run dev
```

## What I would do next

Fill in the edit form with the saved details, replace the old resume on upload, check the input on the server too, and add a database script.

## Hosted copy

https://yourhr-app.onrender.com

## License

MIT
