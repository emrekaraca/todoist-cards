# Cards

A micro-review deck for Todoist. One static page, no server, no build step.

## What it does

- Deals 5 open tasks per round. Recurring tasks, tasks already answered, and tasks reviewed in the last 7 days are left out.
- Each answer (done, this week, keep, drop, or a note) writes two breadcrumbs to the task and changes nothing else:
  - a comment `[card] YYYY-MM-DD <verb>[: note]`
  - the label `cards` (= has unprocessed input)
- Completing, dating, rewriting and deleting happen later, in the processing chat.
- A task kept twice comes back without a Keep button: drop it or say what it should become.
- The last answer can be undone from the toast.
- Each card shows the task's comment trail: the last three comments (card answers and ordinary ones), earlier ones on tap.
- Skip moves on without writing anything; the card stays in the deck.
- Park hides a card until a date you pick. It writes `[card] YYYY-MM-DD park until YYYY-MM-DD[: note]` and no label, because nothing needs processing. On that date the card is back in the deck.

## Deploy on GitHub Pages

1. Create a repository on your personal GitHub account (private repos need a paid plan for Pages; a public repo is fine, the code holds no personal data).
2. Add the four files: `index.html`, `manifest.webmanifest`, `icon-180.png`, `icon-512.png`.
3. Repository Settings → Pages → Source: "Deploy from a branch" → `main`, folder `/ (root)`.
4. Open `https://<user>.github.io/<repo>/` on the iPhone in Safari.

## On the iPhone

1. In Todoist: Settings → Integrations → Developer → copy the API token.
2. Open the page, paste the token, "Save and deal".
3. Share → "Add to Home Screen". Open it from the icon once and paste the token again there: the home-screen app has its own storage.

## Privacy

The token is stored in the browser's localStorage on the device and sent only to `api.todoist.com`. A Content-Security-Policy in the page blocks every other network destination. The token gives full access to the Todoist account, so treat the phone as the boundary. "Forget the token on this device" is in Settings.

## API

Todoist API v1, `POST /api/v1/sync`: one full read (`items`, `notes`, `projects`), and per answer one request with two commands (`note_add`, `item_update`). Undo sends `note_delete` and `item_update`. The end screen reads `/api/v1/tasks/completed/by_completion_date` and hides the list if that call fails.

If Todoist refuses a write, the card shows the API's own error text.
