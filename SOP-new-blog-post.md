# SOP: Publishing a New Blog Post on CodeLess

## Overview
CodeLess uses **Notion as a CMS**. You write posts in Notion; pushing to `main` triggers a GitHub Actions build that fetches from Notion and deploys to Vercel.

---

## Step 1 — Write the Post in Notion

Open the Notion database (`25f6db5ab7c54920933b000be52f524b`) and create a new entry. Fill in the required fields:

| Field | Type | Notes |
|---|---|---|
| `Page` | Title | The post title |
| `Slug` | Formula | Auto-generated from title — verify it looks right |
| `Publish Date` | Formula/Date | Set to today or a future date |
| `Published` | Checkbox | **Must be checked** to appear on the site |
| `Tags` | Multi-select | Optional, but recommended |
| `Excerpt` | Rich text | Short description shown in post listings |
| `FeaturedImage` | File | Optional cover image |
| `Collection` | Select | Leave as the default posts collection |
| `Pinned` | Checkbox | Check to pin post to the top of the listing |

Write your content using any of the supported Notion blocks (headings, lists, images, code, callouts, tables, Mermaid diagrams, KaTeX equations, etc.).

---

## Step 2 — Trigger a Deployment

Deployment happens automatically when code is pushed to `main`. Since blog posts live in Notion (not in this repo), you need to manually trigger the workflow.

### Option A — Manual GitHub Actions trigger (recommended)

```bash
gh workflow run astro.yml --repo serverl0rd/codeless
```

Or via the GitHub UI:
1. Go to the repo → **Actions** → **Deploy to Vercel**
2. Click **Run workflow** → **Run workflow**

### Option B — Push a trivial commit to `main`

```bash
cd /home/user/codeless
git checkout main
git pull origin main
git commit --allow-empty -m "chore: trigger deployment for new post"
git push origin main
```

---

## Step 3 — Monitor the Build

```bash
gh run list --repo serverl0rd/codeless --limit 5
```

Watch a specific run:
```bash
gh run watch --repo serverl0rd/codeless
```

The build typically:
1. Installs dependencies (~1 min)
2. Fetches content from Notion API and builds static site (~2–5 min)
3. Indexes search with Pagefind
4. Deploys to Vercel

---

## Step 4 — Verify the Post is Live

Visit `https://codeless.serverlord.in` and confirm the post appears. You can also check the Vercel deployment directly.

---

## Local Preview (optional)

To preview the site locally before triggering a deployment:

```bash
# 1. Set up environment variable
export NOTION_API_SECRET=your_secret_here

# 2. Install dependencies (first time or after updates)
pnpm install

# 3. Start dev server
pnpm dev
# → http://localhost:4321
```

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Post not appearing | Check `Published` checkbox and `Publish Date` is not in the future |
| Build fails | Run `gh run view --log` to see errors |
| Slug is wrong | Edit the `Slug` field directly in Notion |
| Images not loading | Re-upload the image in Notion; Notion CDN links expire |

---

## Key Files (for reference)

| Path | Purpose |
|---|---|
| `constants-config.json` | Site config, Notion database ID |
| `src/lib/notion/client.ts` | Notion API integration |
| `.github/workflows/astro.yml` | CI/CD pipeline |
| `src/pages/posts/[slug].astro` | Post page template |
