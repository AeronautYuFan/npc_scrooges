# Choose Your Own Adventure

This static website asks for a username, then opens the first story prompt. Further questions are loaded from `question_matrix.csv`; the matrix controls question text, weighted response choices, and routing. Choosing an option adds its listed rewards to the player's currency balances. The player name, current question code, and balances are kept in browser session storage for the current tab, and balances start at zero. Shared visual styles, including the theme colors, are in `styles.css`.

To try it locally, serve the repository over HTTP so the page can load the CSV:

```powershell
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000). To publish with GitHub Pages, push this repository to GitHub, then enable Pages in the repository settings and select the branch containing `index.html` as the source.
