# Secret Santa: deploy guide

## 1. Database (Supabase, free)
1. Create a project at supabase.com.
2. SQL Editor > New query: paste `setup.sql`, change `CHANGE_ME_ORGANIZER_PASSWORD` to your own long password, Run.
3. Project Settings > API: copy the Project URL and the anon / publishable key.
4. Open `index.html`, find `var CFG={url:"...",key:"..."}` and paste both values in.

## 2a. GitHub Pages
1. New GitHub repo, upload `index.html`.
2. Settings > Pages > Deploy from a branch > `main` / root > Save.
3. Your site is at `https://YOURNAME.github.io/REPO/`.

## 2b. Vercel
1. Put `index.html` in a GitHub repo.
2. vercel.com > Add New Project > import the repo > Deploy (no build settings needed).

## 3. Run it
Open the site, tap "I'm the organizer", enter your password, add names, draw, and send each person their code.
