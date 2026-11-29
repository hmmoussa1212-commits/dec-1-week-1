# The Hadeer Universe · V8

Private digital world + a weekly planner that builds itself from your routine.

## Deploy to GitHub Pages
1. Upload all files. The workflow must sit at `.github/workflows/deploy.yml`.
   If the web uploader skips the hidden `.github` folder: **Add file → Create new file**, type the name
   `.github/workflows/deploy.yml`, and paste the workflow in.
2. Settings → Pages → Build and deployment → Source: **GitHub Actions**.
3. Push to `main` — it deploys automatically.

## Tested (29 Nov 2026)
- Ticking/unticking CFI tasks, and marking a ticked task as missed, never double-counts hours.
- Undoing a course completion restores the course name.
- Restore replaces all planner and Universe data with the backup (nothing extra left behind).
- Week 1 ticks and wins carry over from the earlier version.
