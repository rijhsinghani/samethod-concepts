# AGENTS.md

Website concept pictures made by SAMethod for small businesses (outreach). See [README.md](README.md) for the short description.

## Where things live

- `index.html`: the page that presents the concept pictures.
- `c/`: the concept pictures (JPEG, 1400 px wide, named `<name>-concept-1400.jpg`).
- `README.md`: one-paragraph description of the repo.

## Checks

There is no build step and no test suite in this repo. Open `index.html` in a browser and confirm that every picture in `c/` loads.

## Rules

- Keep the concept pictures in `c/`, and use relative paths when linking to them.
- Follow the existing naming pattern `<name>-concept-1400.jpg` for new pictures.
- Do not add secrets, tokens or private URLs.
