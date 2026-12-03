# 🍲 2027 Meal Plans

**Site:** https://lydia-wu.github.io/2027_mealPlan/ (wait a few minutes after any change)

```
2027_mealPlan/
├── index.html                  ← home page
├── january-2027-dinners.html
├── february-2027-dinners.html  ← later
```

## First-time setup
1. Create a **public** GitHub repo named `2027_mealPlan`.
2. Run `supabase-setup.sql` in Supabase's SQL Editor (once).
3. Upload `index.html` and `january-2027-dinners.html`, then commit.
4. **Settings → Pages:** Deploy from a branch → `main` → `/ (root)` → Save.
5. Open the site, then January, and look for **✅ Synced**. Check an item on your phone and confirm it shows on your PC.

## Add a new month
1. Upload the new file, such as `february-2027-dinners.html`.
2. Open `index.html`, click ✏️, and add one line under January (skip if Claude gave you an updated `index.html`):
   ```js
   ["2027-02", "February 2027", "february-2027-dinners.html"],
   ```
3. Click **Commit changes**. The site rebuilds on its own.

## Notes
- Each month needs its own save label so checkmarks and meal moves stay separate. January's is set; reuse the same Supabase table.
- When asking Claude for February, attach the January file. Claude will set the label and update `index.html`.
- The home page and month-specific saving were tested with a stand-in for Supabase. Your real **✅ Synced** check is the final test.
- Free Supabase projects pause after a week of low activity. Click **Resume** in the dashboard.
- The site has no login, so anyone who finds it can change checkmarks and meals. Never upload a Supabase **secret** key.
- This is the top level: [2027 Months](https://lydia-wu.github.io/2027_mealPlan/?all)

## Idea for February
Note which January meals were hits, which flopped, and which nights felt rushed.
