# Legion-Fable

**Legion Galaxy** is a single-page browser MMORTS game: choose a faction, build out a continent, research technology, train troops and fleets, and fight battles across the star map. All game state is saved locally in your browser (`localStorage`).

## Running locally

The game is a single static `index.html` file with no build step. Either:

- Open `index.html` directly in a browser, or
- Serve it locally:

  ```bash
  npm start
  ```

  then open http://localhost:8080

## Deployment

A GitHub Actions workflow (`.github/workflows/deploy.yml`) publishes the site to GitHub Pages on every push to `main`. To enable it:

1. In the repository settings, set **Pages > Source** to **GitHub Actions**.
2. Push to `main` (or run the workflow manually from the Actions tab).
