# Joseph Nigro | Research Portfolio

A public-facing portfolio for applied anthropology, cultural heritage, GIS, flood resilience, and ethnographic user research. Built with static HTML/CSS/JavaScript and no dependencies.

## Website

Designed to be published as a GitHub user site in the repository **`josephnigro.github.io`** at **`https://josephnigro.github.io/`**. The site URL is not active until the repository has been created and GitHub Pages enabled.

## Pages

- `index.html` — homepage and selected work
- `about.html` — background and education
- `projects/arborglyphs.html` — South Hills cultural heritage fieldwork
- `projects/resilience.html` — Detroit Arsenal flood resilience
- `projects/kitchen.html` — contextual ethnography and user needs
- `methods.html` — three GCUR studies

## Local preview

```bash
python -m http.server 8000
```

Open http://localhost:8000 after starting the server in this folder.

## Publishing with GitHub Pages

This repository includes `.github/workflows/pages.yml` to publish on each push to `main`. After creating a **public** repository named `josephnigro.github.io` and adding these files to the `main` branch, open **Settings > Pages > Build and deployment** and select **GitHub Actions** as the source. The workflow will deploy the website to the username.github.io address. Note: Pages settings may require additional setup or account approval.

## Notes on research media and accuracy

- Conceptual SVG illustrations are original, **not** photographs or observed data.
- Replace illustrations with field photographs only after clearing permissions, credits, and cultural heritage/community protocols.
- Keep descriptions of roles, funding, graduate status, and forthcoming projects accurate as details change.
- Before making research materials public, check participant anonymity and institutional confidentiality requirements.
- This is a static site: edits are made in the source and published after a commit.
