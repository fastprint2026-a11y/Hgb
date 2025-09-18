
ZAIN.NET Crypto Futures – Full Final (Single-file)
Files:
- final_scanner.html  -> single-file app (HTML + JS + CSS)
- sample_data.csv     -> example CSV for backtest (time,open,high,low,close,volume)
- README.txt

Quick deploy to GitHub Pages:
1. Create a new GitHub repository (public or private).
2. Upload final_scanner.html to the repo (root).
3. In repository Settings -> Pages, set Source to `main` branch and `/ (root)`.
4. Visit username.github.io/repo_name/final_scanner.html

Notes:
- This demo uses sample in-memory candle data. For real scans/backtest, upload CSV or hook real exchange REST endpoints.
- Winrate calculation (UI) counts only Long + Short. Queue/Antrian are ignored per spec.
- Do NOT paste API keys in the public file if you plan to use exchanges for live orders.
