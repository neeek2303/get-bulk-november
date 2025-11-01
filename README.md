# Get Bulk November scoreboard

Static web UI for logging push-up / pull-up progress for the Get Bulk November challenge.

## Local preview

Open `index.html` directly in a browser. The page expects a Google Apps Script Web App endpoint that serves JSON with participants and logs.

## Deploying to GitHub Pages

1. Replace the `APPS_SCRIPT_URL` placeholder in `index.html` with the URL of your deployed Google Apps Script Web App (shared as "Anyone with the link").
2. Commit and push the repository to GitHub.
3. In the repository settings, enable **Pages** and choose the `main` branch with the `/ (root)` folder.
4. After GitHub builds the site, the scoreboard will be accessible at `https://<your-username>.github.io/<repository-name>/`.

## Data API contract

The page issues `GET` and `POST` requests to the Apps Script endpoint:

- `GET` must respond with JSON:
  ```json
  {
    "participants": [
      {"name": "Nikita", "pushVariant": "p1", "pullVariant": "u2"}
    ],
    "logs": [
      {"date": "2025-11-01", "name": "Nikita", "pushups": 30, "pullups": 5}
    ]
  }
  ```
- `POST` requests send plain-text JSON payloads with either `type: "set_participant"` or `type: "log"` and should update the sheet before returning a `200` response.

Ensure CORS is enabled for anonymous access in Apps Script (deploy as Web App and set "Anyone" access).
