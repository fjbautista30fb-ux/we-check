# WeCheck

A web app for programming teachers to check and grade student work against a rubric. I built it after teaching programming courses with 3 to 4 sections of 35 to 40 students each, where checking every student's code by hand was the hardest part of the job.

**Status: in development.** Rubric-based manual checking and grading work today. AI-assisted checking is the goal and is **not built yet**: the repo has only groundwork for it (upload limits and a source-file filter in `src/lib/grader/`), and nothing calls an AI model yet.

## What works today
- **Accounts and approval:** teachers register and wait as `pending_approval` until an admin approves or rejects them. One admin account; the database enforces it.
- **Roles and permissions:** dynamic roles with a permission matrix per role. Every page and server action re-checks access on the server.
- **Admin users page:** filters, search, role changes, add user by invite link, edit, deactivate and reactivate.
- **Courses and sections:** a teacher owns courses, each with any number of sections.
- **Activities with rubrics:** a title, a description of the task, a total score, and criteria with scored levels.
- **Class rosters:** import students from an Excel or CSV file (a template is provided).
- **Student submissions:** a Google Drive link per student, imported from a spreadsheet.
- **Checking:** the teacher picks a rubric level per criterion and adds remarks. The level is copied at save time, so later rubric edits don't change past scores.
- **Grades table and Excel export:** unchecked work counts as 0 in the total and stays blank in the export.

## Planned
- AI-assisted checking: read each student's code, compare it with the problem and the rubric, give a suggested score, and summarize what the student should improve. The teacher stays in control of the final score.
- Upload a PDF of the instructions, as an alternative to typing the task description in the app.

## Tech stack
Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 · shadcn/ui (Base UI) · Supabase (Auth, PostgreSQL, Row Level Security) · Zod · ExcelJS

## Run locally
```bash
npm install
npm run dev
```
Create `.env.local` with your own Supabase project values:
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`
- `NEXT_PUBLIC_SITE_URL`
- `SUPABASE_SERVICE_ROLE_KEY` (server only; never prefix a secret with `NEXT_PUBLIC_`)

Apply the SQL files in `supabase/migrations/` in order. Create the admin account once, following `supabase/ADMIN_BOOTSTRAP.md`.

## Testing
Scripts in `scripts/verify/` attack a running dev server (sign-up, role tampering, row-level security, page access, courses and sections). They create throwaway users with the service-role key from `.env.local` and clean up afterwards. Run one at a time, for example `node scripts/verify/verify-courses.cjs`. There are no unit tests yet.

## Docs
`MD-specs/SPEC.md` (original spec) · `MD-specs/auth-teacher-approval-spec.md` · `docs/auth-phase1.md` (database and security reference)
