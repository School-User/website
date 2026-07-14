# Personal Resume Website

A clean, responsive, single-page resume site. Static HTML/CSS/JS — no build
step, no dependencies. Light/dark theme with a toggle, and a print stylesheet
so you can save it as a PDF.

## Files

| File          | Purpose                                          |
| ------------- | ------------------------------------------------ |
| `index.html`  | Your resume content — **edit this**              |
| `styles.css`  | Styling and theme colors                         |
| `script.js`   | Theme toggle + footer year                       |
| `server.js`   | Tiny zero-dependency static server for hosting   |

## 1. Customize it

Open `index.html` and replace the placeholder content:

- **Name, tagline, contact links** in the `<header>` (email is already set to yours)
- **About** paragraph
- **Experience** entries
- **Projects**, **Skills**, **Education**

Change the accent color by editing `--accent` in `styles.css`.

## 2. Run it locally

Pick whichever you have installed:

```bash
# Node (uses the included server)
node server.js
# → http://localhost:8080

# ...or Python 3
python3 -m http.server 8080

# ...or PHP
php -S localhost:8080
```

Open <http://localhost:8080> to preview.

## 3. Share it with ngrok

[Install ngrok](https://ngrok.com/download) and sign up for a free account, then
authenticate once:

```bash
ngrok config add-authtoken <YOUR_TOKEN>
```

With the site running on port 8080, in a **second terminal** run:

```bash
ngrok http 8080
```

ngrok prints a public URL like `https://random-name.ngrok-free.app`. Anyone with
that link can view your resume while both the server and ngrok are running.

> **Tip:** On the free plan the URL changes each time you restart ngrok. A paid
> plan (or `ngrok http --domain=yourname.ngrok.app 8080`) gives you a stable URL.

## 4. Save as PDF

Open the site in your browser, press **Ctrl/Cmd + P**, and choose "Save as PDF".
The print stylesheet hides the theme button and formats it cleanly.
