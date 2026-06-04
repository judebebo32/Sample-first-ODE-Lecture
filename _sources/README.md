# First-Order Linear Differential Equations

This repository contains a Jupyter Book for a teaching demonstration on first-order linear differential equations, integrating factors, and a chemical engineering mixing-tank application.

## Build locally

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter-book build . --all
start _build\html\index.html
```

## Publish to GitHub Pages

```powershell
git add .
git commit -m "Add Jupyter Book course materials"
git push origin main
ghp-import -n -p -f _build\html
```

Then enable GitHub Pages using the `gh-pages` branch.
