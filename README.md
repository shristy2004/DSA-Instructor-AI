# DSA Instructor AI

A simple DSA instructor web UI that calls a local Node proxy to forward Gemini API requests.

## Setup

1. Open a terminal in `dsa-instructor`.
2. Install dependencies (none required for the proxy itself, but Node 18+ is needed).
3. Start the proxy:

```powershell
cd "C:\Users\shris\Downloads\Day03\Day03\dsa-instructor"
node proxy.js
```

If you want to use a custom API key and port:

```powershell
$env:GEMINI_API_KEY="YOUR_KEY"
$env:PROXY_PORT="5501"
node proxy.js
```

If you want a single command in PowerShell, run:

```powershell
$env:GEMINI_API_KEY="YOUR_KEY"; node proxy.js
```

4. Serve the frontend and open it in the browser.

```powershell
cd "C:\Users\shris\Downloads\Day03\Day03\dsa-instructor"
python -m http.server 5500
```

5. Open `http://localhost:5500`.

## Notes

- `proxy.js` forwards browser requests to Gemini, keeping the API key out of client-side code.
- The frontend uses `http://localhost:5501/generateContent`.
