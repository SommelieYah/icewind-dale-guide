# Icewind Dale starter guide

An interactive beginner's guide to Dungeons & Dragons (2024 rules), set in Icewind Dale.

It's a single static page (`index.html`) with no build step.

## Deploy on Cloudflare Pages

1. In Cloudflare, go to **Workers & Pages → Create → Pages → Connect to Git**.
2. Pick this repository.
3. Build settings:
   - Framework preset: **None**
   - Build command: *(leave empty)*
   - Build output directory: `/`
4. Click **Save and Deploy**.

Every push to the main branch redeploys the site automatically.

## Notes

- Characters, trackers and notes are saved in each visitor's own browser (localStorage). Nothing is sent to a server.
- Rules are summarised from the 2024 Player's Handbook. When the page and your DM disagree, your DM wins.
