git init
"# my-project" | Out-File -Encoding utf8 README.md
git add .
git commit -m "chore: initial commit"
git branch -M main
git remote add origin https://github.com/<your-user>/<your-repo>.git
git push -u origin main
