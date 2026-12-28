# Experiment 10: Version Control and GitHub Submission

## Aim
Push the MongoDB and Express project to GitHub with a proper `README.md`, `.gitignore`, and clean folder structure without exposing secrets.

## Commands Used
```bash
git init
git add .
git commit -m "Experiment 10: Version control and GitHub submission"
git branch -M main
git remote add origin https://github.com/bharat008-star/fsdlab-3rd-lab.git
git push -u origin main
```

## Result
Verified live repository at `https://github.com/bharat008-star/fsdlab-3rd-lab.git` (remote `https://github.com/bharat008-star/fsdlab-3rd-lab.git`):

- HTTP status `200 OK`.
- `README.md`, `.gitignore`, `output/`, and all 12 sequential experiment folders (`Experiment-01-Event-Loop/` through `Experiment-12-MERN-Student-System/`) are visible on GitHub with sequential per-experiment commit history (`01` → `12`).
- Confirmed `node_modules/` and `.env` are **NOT** present on GitHub (only `.env.example` templates are committed).
- Genuine GitHub repository screenshot saved to `output/Experiment-10.png`.
