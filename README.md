# Notes Repo

A notes-sharing platform for students: upload class notes, find them through tags and search, and let AI handle tagging, summaries and moderation.

**[Live demo →](https://notesrepo-mauve.vercel.app)** · **[Portfolio →](https://inspiring-snickerdoodle-481992.netlify.app/)**

## Features

- Sign-up, login and file storage with Supabase
- PDF uploads organised by tags, with search
- AI-powered auto-tagging and summaries of uploaded notes
- Automatic content moderation for uploads
- Community-driven curation of shared resources

## Tech stack

Next.js · TypeScript · Supabase (Auth, Postgres, Storage) · Tailwind CSS · Gemini / Groq AI

## Run locally

```bash
git clone https://github.com/vamsichowdhari5540-create/Notes-Repo.git
cd Notes-Repo
npm install
```

Create a `.env.local` file in the project root:

```
NEXT_PUBLIC_SUPABASE_URL=your-supabase-project-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
GEMINI_API_KEY=your-gemini-api-key
GROQ_API_KEY=your-groq-api-key
```

Apply the database schema from `supabase/migrations` to your Supabase project, then run:

```bash
npm run dev
```

Then open http://localhost:3000.

## Author

**Venkata Vamsi**, Full Stack Developer
[Portfolio](https://inspiring-snickerdoodle-481992.netlify.app/) · [GitHub](https://github.com/vamsichowdhari5540-create)
