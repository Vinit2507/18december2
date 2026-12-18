# AI-Techie Business Overview (static demo)
Single-page dashboard on generated demo data. No build step.

Deploy: push this folder to Git and import it in Vercel (framework preset "Other", empty build command), or run `vercel --prod` inside the folder.

Charts load Chart.js from cdnjs and the font from Google Fonts, so the page needs internet access.
Demo data lives in index.html (arrays inv, pay, exp, proj, EM). There is no backend or login yet.
