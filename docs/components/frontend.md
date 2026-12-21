# User interface (frontend)

There is no separate frontend build. Pages are **Thymeleaf templates rendered by the backend**, styled with Bootstrap 5.3.2 from a CDN and the app stylesheet `static/css/bankapp.css`. JavaScript is limited to small inline scripts and `static/js/theme.js`.

Paths on this page are relative to `backend/src/main/resources/`.

## Pages

| Template | Route | Contents |
|---|---|---|
| `templates/login.html` | `GET /login` | Sign-in form; banners for `?error`, `?logout`, `?registered`; show/hide password |
| `templates/register.html` | `GET/POST /register` | Sign-up form with HTML validation that mirrors the server rules (3–30 chars, 4–72 char password) and a client-side password strength meter |
| `templates/dashboard.html` | `GET /dashboard` | Balance card, Deposit/Withdraw/Transfer forms, the Nexa AI chat widget |
| `templates/transactions.html` | `GET /transactions` | Paginated table (reference, type, signed amount, date) and Previous/Next controls |
| `templates/fragments/layout.html` | n/a | Shared fragments: `head(title)`, `navbar-simple` (auth pages), `navbar-auth` (sidebar + top bar), `footer` |

## How the pieces interact

* **Layout fragments.** Each page pulls in `fragments/layout :: head(...)` and a navbar with `th:replace`. The `head` fragment also renders two meta tags, `_csrf` and `_csrf_header`, which the chat script reads.
* **Current user.** `GlobalModelAttributes` adds `currentUsername` to every model. The top bar uses it for the avatar initial and name.
* **Signed amounts.** `transactions.html` treats `Deposit` and `Transfer In` as incoming (`+$`, green) and everything else as outgoing (`-$`). If a new transaction type is added in `AccountService`, update these conditions too.
* **Theme.** `static/js/theme.js` picks light/dark from `localStorage` key `nexabank-theme` or the OS preference, and sets `data-theme` on `<html>`. Nothing is sent to the server.
* **Chat widget.** An inline script at the bottom of `dashboard.html` posts to `/api/chat` with `fetch`. It disables input while a request is in flight. It treats a redirect or a non-JSON response as an expired session, and shows the server's `reply` text even on HTTP 429. Details: [Nexa AI assistant](ai-assistant.md).

## External assets

Loaded at runtime from public CDNs (not bundled, so offline use renders unstyled pages):

| Asset | Source |
|---|---|
| Bootstrap 5.3.2 CSS and bundle JS | jsDelivr |
| Bootstrap Icons 1.11.3 | jsDelivr |
| DM Sans and Manrope fonts | Google Fonts |

## Placeholder and unfinished UI

These elements render but are **not backed by any code**:

| Element | Location | State |
|---|---|---|
| Sidebar items Accounts, Payments, Cards, Savings, Loans, Investments, Support, Settings | `fragments/layout.html` | Static `<span>`s, not links |
| "Upgrade to NexaBank Plus" promo | `fragments/layout.html` | Static |
| Top-bar search box, notifications bell, Analytics tab | `fragments/layout.html` | No handlers |
| "Pay bills" card | `dashboard.html` | Marked *Coming soon* |
| "Recent transactions" card | `dashboard.html` | Static empty state; links to `/transactions` rather than listing rows |
| "Your spending" card | `dashboard.html` | Says insights are not yet calculated |
