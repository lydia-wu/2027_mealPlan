# Context: Lj's monthly dinner plan project (paste into a new chat)

## How to help me
Mom of two (infant + toddler), desk job, Colorado. Little time: keep answers short and simple, do the coding for me, ask about use case and improvements. Get my approval on recipes and calendar BEFORE building. I'm on the free plan, so be efficient. For a new month I'll attach the last month's HTML: reuse its design and code.

## Meal rules
- Dinner only (breakfast: eggs/yogurt parfaits/oatmeal; lunch: leftovers). 5-6 recipes rotated through the month.
- Feeds 2 hungry adults + 2 toddlers (~3 large adult servings) plus leftovers. Soft, warm, easy-to-chop food.
- Dinner 5:15pm; 1-1.5 h to cook before; can shop/prep mornings. Cook 3-4x/week, shop 2-3x/week max. Limited freezer space.
- Sun: kids leftovers, adults takeout. Mon: Book Club (no cooking), need leftovers for Monday lunch.
- Whole food, no preservatives/added sugar, seed-oil-free, organic only if price is close. No allergies.
- Proteins: shrimp, fish, chicken, tofu preferred. Love beans (canned, not dry). Dislike beets.
- Greek/Mediterranean or Cantonese; colorful, seasonal (Colorado), herbs/spices. Follow Jason Fung and William Li (Eat to Beat Disease); brain, cholesterol, bone health.
- Cookware: cast iron, dutch oven, sheet pans, Ninja Foodi. Max ~3 pans. Microwave-friendly leftovers.
- Greek Orthodox strict fast dates have no meat, dairy, eggs (I give dates each month). Assumed OK: olive oil, shellfish.
- Budget goal $300; stores Costco, Safeway, H-Mart (backups Whole Foods, Walmart, King Soopers).

## Pantry
- Homemade: yogurt, kefir, sourdough, chicken and beef stock (keep off lists). No bones needed in January.
- Costco: bread flour 12 lb $8.99 every 2-3 weeks; whole milk 2 gal $7.10 every 1-1.5 weeks.
- Have: whole wheat flour, olive oil, spices, brown rice, vinegars, garlic powder, cornstarch, walnuts, pistachios, soy sauce (use instead of tamari). Confirm again each month.

## January 2027 (built, approved with later swaps)
- Recipes: avgolemono chicken soup; turkey meatballs + red cabbage/white beans + yogurt sauce; Greek chicken stew; ginger-scallion tofu + black beans + rice; lentil soup + crispy tofu side (raw Costco tofu); tomato-garlic shrimp + white beans. All beef, lamb, salmon removed (for January cost).
- Cook: 1 avgo, 2 turkey, 5 lentil, 7 tofu, 9 turkey, 13 shrimp, 14 avgo, 19 chicken stew, 20 lentil, 23 tofu, 26 turkey, 27 shrimp, 30 tofu.
- Leftovers: 6 turkey, 8 lentil, 12 turkey, 15 shrimp, 16 avgo, 21 stew, 22 lentil, 28 turkey, 29 shrimp.
- Fast dates: 1/5, 13, 15, 20, 22, 27, 29.
- Grocery estimate ~$392 (rough).

## Website
- Repo/site: https://lydia-wu.github.io/2027_mealPlan/ (GitHub Pages, deploy from main root, no workflow).
- Files: index.html (opens current month; MONTHS array, one line per month), january-2027-dinners.html, README.md, supabase-setup.sql.
- Month page: tab 1 = Today box, tap-to-expand calendar, swap meals, weekly health cards, recipes; tab 2 = shopping trips with checkboxes, prices, stores.
- Supabase: table meal_state(key text, value jsonb), no login, URL and publishable key are in the HTML. Keys are prefixed by month.
- For a new month change: MONTH="2027-02/", localStorage names "jan27"/"jan27p", all dates (date math, calendar start offset, day count, weeks, fast dates, trips, Today box), and index.html MONTHS.

## Status (Dec 3, 2026)
Files delivered. Live Supabase sync not yet confirmed. Next: upload, test ✅ Synced, then February (ask which January meals were hits, flops, rushed nights).
