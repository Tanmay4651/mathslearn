MATHSLEARN — BLOGGER-STYLE EDUCATIONAL PUBLISHING PLATFORM

WHAT IS INCLUDED
- Public homepage and article listing
- Article detail pages
- Category filtering and search
- Article Studio with visual and Markdown + LaTeX modes
- Browser-local draft saving
- Export Markdown article and updated articles.json for GitHub publishing
- MathJax equation rendering

HOW TO USE
1. Extract this ZIP.
2. Upload the CONTENTS of this folder to the root of your existing GitHub repository (Tanmay4651/mathslearn).
3. Keep the folder structure exactly as provided.
4. Ensure GitHub Pages is enabled from Settings > Pages, branch main, folder /(root).
5. Open https://tanmay4651.github.io/mathslearn/

HOW TO WRITE AND PUBLISH
1. Open https://tanmay4651.github.io/mathslearn/admin/
2. Write a title and article.
3. Use Visual editor for basic formatting, or Markdown + LaTeX mode for advanced writing.
4. Click Export for GitHub. Your browser downloads a Markdown file and articles.json.
5. In GitHub, upload the Markdown file into the articles/ folder.
6. Replace the root articles.json with the downloaded one.
7. Commit changes. GitHub Pages deploys the update.

IMPORTANT LIMITATIONS
- GitHub Pages is static hosting. This version does not provide secure user accounts, public multi-user publishing, server-side drafts, or comments.
- Drafts are saved in the current browser only.
- The editor exports files; it does not push directly to GitHub. Do not put a GitHub personal access token in browser JavaScript.
- MathJax and Google Fonts load from external CDNs, so internet access is required for those features.
- The included Markdown parser is a lightweight built-in fallback; advanced Markdown preview uses marked.min.js if you add a local copy. Article rendering currently falls back to escaped text if that library is absent.
