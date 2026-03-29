# Promptly Website

Static site for [promptlyconsulting.com](https://www.promptlyconsulting.com), deployed via Vercel.

## Structure

```
/
├── index.html          # Main site (Home, About, Intel, FAQ, Contact)
├── vercel.json         # Vercel deployment config
└── posts/
    ├── 5-genai-prompts-every-business-owner-should-know.html
    ├── chatgpt-vs-claude-vs-copilot.html
    ├── why-genai-projects-fail.html
    ├── genai-adoption-58-percent.html
    └── how-to-write-a-prompt.html
```

## Deployment

Connected to Vercel via GitHub. Every push to `main` triggers a production deploy.

To add a new blog post:
1. Create a new HTML file in `/posts/` following the existing post template
2. Add a card for it in the Intel section of `index.html`
3. Push to `main`

## Local Development

No build step required — open `index.html` directly in a browser or use any static server:

```bash
npx serve .
```
