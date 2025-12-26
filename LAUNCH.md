Local launch instructions for the Stopwatch project

Options to run the site locally:

1. Quick (Python 3 built-in HTTP server)

```bash
# From project root (where index.html is)
python -m http.server 8080
# then open http://localhost:8080 in your browser
```

2. Node (http-server via npx or global install)

```bash
# Using npx (no global install required)
npx http-server -c-1 . -p 8080
# or, install globally:
# npm install -g http-server
# http-server -p 8080
```

3. VS Code "Live Server" extension

- Install "Live Server" and click "Go Live" from the status bar while the workspace is open.

Notes/Tips

- If assets from CDNs (Bootstrap, Font Awesome, jQuery CDN) fail to load, ensure internet connectivity or switch to the local `jquery.js` already bundled in the repo.
- Open the browser console (F12) and check the Network tab for 404s if things look broken — it will show missing files and incorrect paths.
- To use `npm start` (convenience), run `npm install` then `npm start` (if `package.json` exists).
