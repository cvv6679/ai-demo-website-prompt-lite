# AI Demo Website Prompt (Lite)

A free, beginner-friendly prompt for AI coding agents (Google Antigravity, Cursor, Claude Code, Copilot agent mode) that turns a small spreadsheet of local businesses into one simple demo landing page per business, ready for free static hosting.

## How to use
1. Put `leads.csv` (columns: name, city, phone, category) in an empty folder.
2. Open the folder in your AI agent and paste the prompt below.
3. Check the pages in your browser, then deploy the `site/` folder (for example to Cloudflare Pages).

## The prompt
```
You are working in this folder. Read leads.csv.
1. Design ONE clean, mobile-first landing page template for a local service business:
   hero with the business name and city, 3 service cards based on the category,
   a "Call now" button using the phone number, and a short footer.
2. For every row, create site/<slug>/index.html where slug = lowercase business name with hyphens.
   Fill in that business's name, city, phone and category-specific services in natural English.
3. On every page add a small notice at the top: "This is a free demo made for <name>. Not your official website.
   Ask us to remove it anytime." and add <meta name="robots" content="noindex, nofollow">.
4. Create site/index.html with no list of businesses (just a short note), and site/_headers with "X-Robots-Tag: noindex".
5. Open three pages in a browser at mobile, tablet and desktop width and fix any layout problems.
6. Report what you built. Do not deploy anything until I say so.
```

## Be respectful
Demo pages are for a single, personal introduction. Contact each business once, on one channel, and never again if they say no.

## Full workflow
The complete method (finding businesses without a website, the full master prompt, outreach, delivery and n8n automation) is taught in the course **AI Website Client Machine**: https://xenlogy.com/course/ai-website-client-machine?utm_source=github&utm_medium=readme&utm_campaign=free_listing
