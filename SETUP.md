# How to publish this folder as a GitHub repo

The folder `launch/prompts-repo/` is already structured as a complete repo.
Run these commands when you're ready to publish:

```bash
# 1. Create the repo on GitHub first (web UI), name it `listforge-prompts`
#    under your GitHub org/user. Make it Public. No README/LICENSE/gitignore.

# 2. From the listforge project root:
cd launch/prompts-repo
git init
git add .
git commit -m "Initial commit: extract prompts from listforge.dev"
git branch -M main
git remote add origin https://github.com/Dariamks/listforge-prompts.git
git push -u origin main
```

After pushing, **update two places in the main listforge codebase**:

1. `components/Footer.tsx` — replace the placeholder URL
   `https://github.com/listforge/prompts` with your actual repo URL.
2. (Optional) Add a README badge or "Used by listforge.dev" section.

## Keeping it in sync

The simplest path: every time you change `lib/listing-prompts.ts` in the
main app, run:

```bash
cp lib/listing-prompts.ts launch/prompts-repo/listing-prompts.ts
cd launch/prompts-repo && git add . && git commit -m "Sync prompts" && git push
```

Or set up a tiny CI job. Don't over-engineer this — manual sync is fine
until you're shipping prompt changes weekly.
