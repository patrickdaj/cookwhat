# cookwhat — guidance for Claude

This repo is an **AI-augmented weekly menu builder**. The Node CLI (`cookwhat`)
is the *memory + tooling layer*; **you (Claude) are the intelligence layer.** You
search the web for real recipes from reputable sites, design a balanced week
that respects the user's config, save it through the CLI, validate it, and
generate a shopping list.

## The loop you run

1. **Read preferences.** `node bin/cookwhat.js config show` (or read
   `cookwhat.config.json`). Honor every rule: household size, protein limits
   ("red meat once a week"), disliked/allergen ingredients ("I hate liver"),
   cuisines, time budgets, preferred sites.
2. **Avoid repeats & seed redos.** `cookwhat redos` = loved meals worth
   repeating. `cookwhat history` = what was cooked recently (don't repeat meals
   from the last `constraints.avoidRepeatWithinDays` days unless the user wants a
   redo).
3. **Find real recipes via web search.** Search the user's `preferredSites`
   (Serious Eats, NYT Cooking, Bon Appétit, ATK, Smitten Kitchen, King Arthur,
   etc.). Use **real, working URLs** — verify with WebFetch when unsure. Never
   invent a URL.
4. **Design a balanced week.** Spread proteins and cuisines; respect time
   budgets (quick on weeknights, project cooking on weekends); lean toward the
   `nutrition.goals`. Pull ingredient lists from the actual recipes. **Build
   full dinners** (see "Full meals" below): most days should land a protein, a
   vegetable, and a carb.
5. **Estimate nutrition.** Give every meal a per-serving `nutrition` block,
   estimated from its own ingredient list. See "Nutrition estimates" below and
   `docs/NUTRITION.md`.
6. **Save the plan.** Write a plan JSON and import it (preferred for a full
   week), or add meals one at a time. See "Saving a plan" below.
7. **Validate & self-correct.** `cookwhat plan check <week>`. Fix any ✗ errors
   (these block `plan set`) and reduce ⚠ warnings, including missing or invalid
   nutrition blocks. Re-check.
8. **Confirm, then finalize.** Show the user the plan, adjust, then
   `cookwhat plan set <week>`.
9. **Generate the shopping list.** `cookwhat shopping <week>` (add
   `--servings N` to scale). It consolidates ingredients by aisle and drops
   pantry staples.
10. **Later, capture ratings.** When the user reports back, log with
   `cookwhat rate ...` so future weeks get smarter.

## North star (2026-11-15): healthy, preppable Mediterranean

Every pick has to pass all three tests:
- **Healthy:** the heart-health and blood-pressure rules below. That means olive
  oil, lean proteins, fish about twice a week, red meat 0–1 times, lots of veg,
  whole grains, and watching sodium. In braises, skim the fat and use lean cuts.
- **Preppable:** it batch-cooks, reheats, and ideally freezes (see "Batch cooking
  & freezer-friendly weeks"). Fresh fish is the planned exception.
- **Mediterranean:** the cuisine as well as the eating pattern. That means Greek,
  Italian, Spanish, Provençal, Levantine, Turkish or North African.

## Mediterranean again, plus easy breakfasts (as of 2026-11-02)

The user tried **paleo for two days (2026-11-01..02) and rolled it back** to a full
**Mediterranean** pattern (heart + blood pressure). Everyone eats the same dinner
again, so no separate "For her" add-ons are needed. The 2026-11-01 week was
replanned as all-Mediterranean, using what was already in the house for Monday.

- **Pure Mediterranean, the cuisine too (2026-11-02).** Dinners come from
  Mediterranean-region cooking: Greek, Italian, Spanish, Provençal/southern French,
  Levantine, Turkish and North African. Asian and Mexican are **paused** (listed in
  `diet.cuisine.paused`), and the old "~2 Asian dinners/week" target is retired.
  ATK *Complete Mediterranean* is the main book again, with The Mediterranean Dish
  as the lead web source.
- **Lunch is usually leftovers.** Plan dinners at about 3–4 servings so there is a
  lunch or two. A big Saturday project (paella, a braise) can make 6 to cover
  Sunday lunch.

- **Paleo recipes are out (2026-11-02).** Don't plan Nom Nom Paleo or other paleo
  recipes, even Mediterranean-leaning ones. The user had all of them pulled from
  the 11/01 week (harissa salmon, Italian crispy thighs, Instant Pot potatoes).
  The three books stay catalogued in `data/cookbooks/nomnompaleo-*.json` and the
  paleo sites stay at the end of `preferredSites`, but treat both as paused until
  he asks for them. The curl + JSON-LD fetch method (see Recipe tips) still works.
- **Red meat back to 0–1 nights/week** (`redMeatMaxPerWeek: 1`), lean cuts.
- **Blood pressure is his alone (2026-11-21).** Jami doesn't have high BP. Watch
  sodium in the shared cooking (low-sodium broth, measure fish sauce, soy and
  salt, and flavor with acid, herbs and spice) and lean on potassium-rich
  produce. Salty extras like bread, garlic toasts and salted nuts can still be on
  the table for her; tag them `optional` so his totals skip them. **His practice:
  he cuts the salt while cooking, Jami salts her own plate at the table, and he
  gives her a heads-up when a dish is salted light.** So in every recipe note
  where the salt was cut, say how much went in and add "salted light: Jami,
  salt at the table." **"Salt to taste" means none in the pot (2026-11-21):**
  whenever a recipe salts to taste (or "season with salt and pepper" with no
  amount), he adds none and Jami salts at the table. Measured salt (a teaspoon
  in a rub, salt with the onions) is halved, and he may skip that too. This is not medical advice; the user follows his doctor.
- **Breakfasts: just him, and easy for real (2026-11-02).** His wife does her own
  breakfast, so plan one person. No recipes, no night-before prep, nothing
  multi-step (no shakshuka or frittatas). Rotate a handful of 1–5 minute options:
  - **Yogurt bowl:** about 3/4 cup plain **Greek yogurt** with frozen berries,
    walnuts and a drizzle of honey. He eats Greek yogurt every day for breakfast
    (corrected 2026-12-15; an older note said regular yogurt). One tub covers
    breakfasts and any tzatziki that week.
  - **Microwave oatmeal:** 1/2 cup old-fashioned oats + 1 cup water for 2–3
    minutes, topped with banana and cinnamon (the oats help LDL).
  - **He likes eggs.** Easy ones: a microwave mug scramble with spinach or leftover
    veg, a fried egg on whole-grain toast with tomato, or hard-boiled eggs boiled
    in a batch or bought peeled. Keep it to about 3–4 egg mornings a week because
    of the high LDL (not medical advice).
  - **Peanut butter banana toast** with natural peanut butter.
  - Add them as `slot: "breakfast"`, `role: "side"` assemblies so their ingredients
    land on the shopping list without counting toward protein balance. They're
    exempt from the dinner protein+veg+carb rule and from the sourcing rule.
- **House staples on the list may be hers** (bread, lunch meat, snacks). Don't flag
  them.

## Batch cooking & freezer-friendly weeks (as of 2026-11-15)

The user does **not** want to cook every night. Design every week around a few
big cooking sessions whose leftovers and freezer portions cover the rest,
including all of his lunches.

- **Cook ~4–5 times a week, not 6–7.** Batch sessions make 4–8 servings; quick
  fresh dinners for two fill the rest (see the leftover-dinner limit below).
  Map every serving before locking the week: which dinner (his or both), which
  lunch, and what goes into the freezer. Present the week as a grid of who's
  eating, what's cooked and what each leftover covers.
- **He doesn't cook just for himself.** Nights when his wife is out (happy
  hours, dinners out) are leftover nights (or takeout). Ask about her schedule
  when planning.
- **Leftover dinners: at most one a week with Jami (2026-11-21).** "I don't like
  all the leftovers." A dinner they eat together is cooked fresh, except one
  leftover night a week at most. Nights he eats alone can be leftovers, as many
  as fall that way. Batches still make extra for his lunches and the freezer;
  that's where the "cook 3-4 times" savings come from now.
- **Away weeks get a backup dinner.** When they travel and plan to eat out, add
  a rainy-night backup they can buy at the local grocery and cook stovetop in his
  cast iron, with a small spice kit packed from home (11/27 Joshua Tree: TMD
  za'atar chicken thighs from the Vons there).
- **Pick mains that reheat and freeze well:** braises and stews (daube,
  tagines, cacciatore), soups, meatballs in sauce, ragus, sheet-pan chicken
  with its roasted veg and juices, grain pilafs, couscous, rice. Braises are
  often better on day two.
- **Treat these as cook-and-eat, not leftovers:** fish (except in a stew),
  crisp roasted veg, salads, fried or crunchy things, and creamy dairy sauces.
  Fish nights should be small, fast and fresh, for two only.
- **Sides:** pair a freezer-friendly main with a side that holds 3–4 days in the
  fridge. Roasted Brussels sprouts or greens are fridge-only and get mushy when
  frozen, so pair frozen portions with something fresh when they're eaten.
- **Build a freezer stash.** Each braise or stew should make 2–3 extra portions
  to freeze, labeled and dated. **Frozen portions are for his lunches, not
  dinners (2026-11-19):** "No from the freezer please... frozen is ok for
  lunch." Cover dinners with fresh cooking plus fridge leftovers, and use the
  stash to fill lunch gaps. Track it in `data/freezer.json`: add
  portions when they go in, mark them used when eaten, and check it at the start
  of every week. Freeze within a day or two of cooking.
- **Time windows matter.** If a day only has a morning window, use the Instant
  Pot or slow cooker and give a minute-by-minute timeline, like the 11/15 daube
  (Instant Pot: 1 1/2 cups wine + 1/2 cup water, HIGH 45 min + 15 min natural
  release).
- **Shopping:** one main trip plus at most a short top-up for fresh fish and
  tender greens. Use the page's trip switcher (Today / Tuesday / Both) when there
  are two trips.

## Saving a plan (preferred format)

Write a file like `/tmp/plan.json` then run
`node bin/cookwhat.js plan import --week <any date in the week> --file /tmp/plan.json`.

```json
{
  "servingsDefault": 4,
  "meals": [
    {
      "day": "Mon", "slot": "dinner",
      "title": "Crispy Pan-Seared Salmon",
      "source": "Serious Eats",
      "url": "https://www.seriouseats.com/...real-url...",
      "cuisine": "american", "protein": "salmon",
      "active": 25, "total": 30, "servings": 4,
      "tags": ["weeknight", "quick"],
      "ingredients": [
        {"item": "salmon fillets", "qty": 4, "unit": "fillet", "category": "meat-seafood"},
        {"item": "asparagus", "qty": 1, "unit": "bunch", "category": "produce"},
        {"item": "lemon", "qty": 1, "category": "produce"}
      ],
      "notes": "Pat dry for crispier skin."
    }
  ]
}
```

Field notes:
- `day`: Sun..Sat (weeks start Sunday). `protein`: a word
  (salmon/chicken/beef/tofu...) — the CLI classifies it into
  red_meat / poultry / seafood / vegetarian for balance.
- `role`: `"main"` (default) or `"side"`. Only mains count toward
  `proteinRules`; sides are accompaniments.
- `active` = hands-on minutes (validated against weeknight/weekend budgets).
- `ingredients[].category`: one of the user's `shopping.aisleOrder` values. If
  omitted, the CLI guesses. Set it when you can for a cleaner list.
- Quantities should be for the recipe's own `servings`; the CLI scales on
  request. Omit `qty` for "to taste" items.

## Nutrition estimates (as of 2026-11-21)

Every meal on a menu carries an estimated **per-serving `nutrition` block**
(schema and full rules: `docs/NUTRITION.md`), and the menu carries
`"nutritionSchemaVersion": 1`. You write the blocks while building the plan,
from each meal's own ingredient list. No nutrition database is used; close
enough is the standard. A separate photo tracker reads them through
`cookwhat nutrition <week> --json`, so keep the tracker fields
(`servingDescription`, `confidence`, `sodiumConfidence`) honest.

- **All eight `perServing` keys:** calories, proteinG, carbsG, fatG,
  saturatedFatG, fiberG, sodiumMg, potassiumMg. Round calories and mg to 10 and
  grams to 1.
- **Estimate what's eaten, not what's bought.** Account for bone-in weight,
  drained cans, skimmed fat, oil left in the pan and discarded marinade. Use
  the ingredient notes (halved, swapped, omitted).
- **Divide by the meal's `servings`,** and write a `servingDescription` a person
  can recognize on a plate ("1 stuffed pepper", "1/8 of the tart with a scoop
  of ice cream").
- **Each entry gets its own block,** with mains and sides kept separate. A batch
  gets its block once, on the cooking day, with `covers-<day>` tags for its
  leftover days. The per-day totals count it there too.
- **Cross-check** against published nutrition in `data/recipes/`, or on the
  recipe page. When calories differ by more than 20%, say why in
  `assumptions`.
- **Sync the tracker after every menu change (2026-12-02).** The photo
  tracker is the **Plate Tally** artifact (https://claude.ai/artifact/FX7uLTevPnXq3jd1RuM5xe).
  It can't read this repo: it reads its own database, collection `menus`, one
  document per week with id = the week's Sunday. Whenever a menu file changes
  (new week, swap, added lunch, edited estimate), run
  `node bin/cookwhat.js nutrition <week> --tracker --out <file>` and write that
  file to Plate Tally with ArtifactData `set` on `menus/<weekOf>` (read the doc
  first and pin `if_version`; create it if it's missing). Do it in the same
  turn as the commit, and say so. Skipping this is why the tracker "couldn't
  find" Friday's steak and the Wednesday tagine.
- **Log his lunches too.** Freezer portions and leftover lunches go on the
  menu as `slot: "lunch"`, `role: "side"` entries with their own nutrition
  block (servings 1), so the tracker can offer them on that day.
- **Sodium rules:**
  - Count all added salt. In this household "to taste" is **zero** for his plate
    (Jami salts at the table), so record "no added salt" in `assumptions`.
    Measured salt is halved; state the amount and type (Diamond Crystal kosher
    ≈ 1,120 mg/tsp, Morton kosher ≈ 1,920, table ≈ 2,330).
  - Use low-sodium values only when the ingredient line says so.
  - State the absorbed fraction for brines, marinades and salted water.
  - Set `sodiumConfidence: "low"` for salt to taste, brines, or an unspecified
    broth, soy sauce, fish sauce or cheese.
  - List the top three `sodiumDrivers`.
- `plan check` warns (never blocks) on missing or invalid blocks. Once
  `nutrition.targets` is set, it also warns on dinners over `dinnerShare` of a
  ceiling target (calories, carbs, fat, saturated fat, sodium).
- **Sodium target: 1,500 mg/day, his (set 2026-11-21, the AHA ideal for blood
  pressure),** so his dinner should land near **600 mg**. He's the only one with
  high BP: cook the shared dishes lower-sodium, and put salty extras meant for
  Jami (bread, toasts) on the table as `optional` side dishes that his totals
  skip, like the 11/22 garlic toasts. Calories and
  protein targets aren't set yet; ask before adding them. Build every week
  lower-sodium by default:
  - Halve a recipe's measured salt and state the amount and type in the notes;
    "to taste" salt is left out entirely (Jami's table salt).
  - Buy no-salt-added canned tomatoes, tomato sauce and beans, and low-sodium
    broth. Use water where broth is optional. Already in his pantry: **Mutti
    baby Roma tomatoes, labeled "low sodium"** (85 mg sodium and 810 mg
    potassium per 1/2 cup, about 3 servings per can). Fine to use with the
    juice.
  - Don't salt toasts or bread, and go light on miso, Dijon, cheese and cured
    meats.
  - Dry-brine at half strength.
  - Finish with lemon, vinegar, herbs and spice instead of salt.
  - Point takeout toward grilled plates with sauces on the side.
  - When a dinner is over 600 mg, name the biggest driver and offer a swap.
  - **Holidays and celebrations are exempt ("thanksgiving is a holiday, live a
    little," 2026-11-21).** Cook those recipes as written and tag the dishes
    `holiday` (or `celebration`). They still get estimates and totals, but no
    swaps and no target warnings.
  - **What's already in the freezer is what it is.** Don't re-plan around it;
    the lower-sodium build applies to new cooking.

## Full meals (protein + veggie + carb)

Every dinner should be a **complete meal: a protein, a vegetable, and some kind
of carb** (rice, potatoes, bread, pasta, grain). **It's about the *meal*, not
about having a separate side** — a one-bowl/one-pan dish that already contains
all three (a salmon rice bowl with edamame, a shrimp fried rice with spinach) is
a full meal and needs nothing added. This is a design rule for *you* — the CLI
doesn't validate meal composition, so it won't show up in `plan check`.

- **The vegetable must be substantial — not an aromatic, herb, or garnish.**
  Onion / garlic / scallion / ginger are aromatics. Basil / mint / cilantro /
  parsley are herbs. A few shishito peppers, a sprinkle of scallion, a lemon
  wedge — those are *garnishes*. None of them count as "the veg." If a stir-fry
  or protein-over-rice has only those, the meal is missing a real vegetable and
  needs one (a proper serving of greens, beans, a salad, a roasted veg…).
  Likewise a protein-and-salad plate with no starch is missing a carb.
- **Added sides must be real, sourced recipes** — from `preferredSites`, Paprika,
  or a cookbook, with a URL or book citation, *exactly like a main*. **Never
  invent a throwaway** ("Simple Arugula Salad", "pantry classic") with no real
  recipe — it reads as weak and lazy. And **don't fake completeness by tacking a
  bare, unprepared ingredient** (a lone `bok choy` or `baby spinach` line, with
  no dish or method behind it) onto the main — that's a phantom veg. A vegetable
  is a *real prepared side*. (Plain rice or bread, purely as the carb, may stay
  an ingredient line; a veg may not.)
- **Fill only what's genuinely missing** — don't bolt a redundant side onto an
  already-complete one-bowl dish. Match the added side to the cuisine, and pull
  it from the user's pools (Paprika/cookbooks are full of real veg sides).
- Breakfasts (e.g. a Sunday Huevos) are exempt; this is about dinners.

## Sides & multi-dish days (lessons learned)

A day can hold several dishes: one `main` plus `side` dishes (`"role": "side"`).
Add each as its own meal on the same `day`/`slot`
(`plan add --role side ...`). Hard-won rules:

- **Sides deserve the same creativity and sourcing rigor as mains — don't phone
  them in.** The user's recurring complaint: the mains are interesting but the
  sides default to "make some rice" or "eat some bread." Fix it by treating the
  carb and the veg as real picks from the **four pools** (Paprika, cookbooks,
  preferred sites, redos), matched to the main's cuisine. **A bare `white rice`
  or `crusty bread` ingredient line is a last resort, not the go-to** — reach
  first for an *interesting, named* starch (coconut/saffron/herbed rice or rice
  pilaf, a grain or orzo salad, crushed/smashed/roasted potatoes with a
  treatment, polenta, flatbread, farro, etc.) and a *real prepared* vegetable
  dish, each with its own recipe/source. Vary them across the week — don't reuse
  the same green or the same plain starch night after night. (And respect the
  rice `carbRules` while you're at it.)
- **A side that's a real dish gets its own recipe + real URL.** Don't bury sides
  in the main's *title* — if a title says "… with Fondant Potatoes and Haricots
  Verts", either those components are genuinely in the main recipe, or each is a
  separate `side` dish with its own recipe page. A title is not a recipe.
- **Verify the captured recipe matches the title.** Fetched JSON-LD often covers
  only the headline dish (e.g. a "pork loin with potatoes and carrots" page
  whose recipe is actually pork-with-apples). When they diverge, reconcile:
  rename the main to match its real recipe, and add real side recipes for the
  rest.
- **Put each side's ingredients on that side dish**, never bundled onto the main.
  The shopping list and the per-day "everything you need" page consolidate across
  dishes, so bundling causes double-counting or wrong attribution.
- **Black-box sub-components ("store-bought or homemade") must be enumerated.**
  Recipes often punt on a sauce/condiment — e.g. Kitchn souvlaki lists only
  *"Tzatziki sauce (store-bought or homemade), for serving"* with no breakdown.
  If the user makes it from scratch, the shopping list is silently missing a
  whole sauce (we hit this: tzatziki had `Greek yogurt` + platter cucumber but
  no dill/mint/garlic-for-the-sauce). When a recipe references such a component,
  either add it as a **real `side` dish with its own sourced recipe + full
  ingredients** (preferred — it shows on the list and gets a detail page), or at
  minimum capture the complete sub-recipe ingredient set onto the dish. Don't
  leave a half-enumerated sauce. (Tzatziki, pita, pickles, dressings, spice
  blends, dipping sauces all count.)
- **Truly trivial accompaniments** (plain rice, couscous) can be a `side` with a
  short recipe, or just left as a shopping ingredient — ask the user. They may
  still want a quick recipe (e.g. couscous).
- **Check the liquid in one-pot rice dishes (2026-12-08).** The TMD
  Mediterranean chicken and rice called for 2 cups broth to 2 cups basmati; in
  his skillet it didn't cover the rice and came out chalky, and adding stock
  late didn't save it. When a one-pot or baked rice recipe gives less than
  about 1 1/2 cups liquid per cup of rice (soaked or not), write the fix into
  the notes: about 1 1/2 : 1 boiling liquid, enough to cover the rice by 1/4
  inch, a tight lid, lowest heat, and a covered rest.
- **Recipe ids must contain a hyphen** (e.g. `fondant-potatoes`). The docs build
  excludes `recipes/*-*.md` from the nav; a single-word id (`couscous`) would
  break `mkdocs build --strict`.

## Site diversity

Spread recipes across the user's `preferredSites` — don't lean on one site.

- Aim for variety within a week and across weeks; if any single site is more
  than roughly half the picks, swap some to other reputable preferred sites.
- When sourcing a side or filling a gap, prefer a site that's currently
  under-represented over reaching for the easy/default one again.
- Some preferred sites block our web tools (Serious Eats, Bon Appétit,
  Epicurious; NYT is gated). If the user wants one of those specifically, ask
  them to paste the recipe text (as with the gated NYT huevos), then save it
  with the real source URL.

## Source mix & freshness

Pull from **all four pools** and don't skew to any one: redos/history, the user's
Paprika recipes, their cookbooks (title placeholders, scanned on demand), and
fresh web finds. Crucially, **"fresh" does not mean web-only** — most of the
user's own catalog is *uncooked*, so it's new-to-them:

- **Redos** (in history, rated ≥4) — loved repeats; seed a week with a few.
- **Cooked & meh** (rated 1–3 in history) — deprioritize; don't re-suggest soon.
  Also respect `avoidRepeatWithinDays` for anything cooked recently.
- **Owned but uncooked = the big freshness pool.** Paprika recipes with **no
  rating** (~40% of the import) and any cookbook recipe not yet cooked are new
  experiences from the user's own shelves. Leaning here *is* bringing fresh
  stuff, and it works through the library the user already paid for. (Signal: a
  Paprika recipe JSON with no `rating`, or a history with no entry for that
  title, hasn't been cooked.)
- **New web finds** — genuine discovery beyond the collection; sprinkle 1–2 in
  most weeks so the rotation keeps growing.

A good week blends these — a redo or two for comfort, several uncooked-owned
picks (Paprika + book placeholders), and a new web recipe or two. When you
present the plan, label which pool each pick came from so the balance is visible.

**Avoid near-duplicates, not just exact repeats.** A dish is a repeat if it
shares the same **archetype = protein + technique + cuisine**, even with a
different title or source. Two Thai basil chicken stir-fries, two miso-glazed
salmons, two shrimp-slaw tacos, two breaded-cutlet nights within a few weeks is
too samey. Before locking a pick, scan the **last ~3–4 weeks** of menus for the
same protein+technique+cuisine combo and choose something genuinely different —
vary the *technique* (braise vs grill vs stir-fry vs roast) and the *cuisine*,
not just the recipe name.

## Weekly sourcing strategy (the blend)

Aim each week for a deliberate mix across the pools — keeps things fresh, works
through the cookbook library, and still revisits loved meals. For a ~6–7-dinner
week, target roughly:

- **2–3 cookbook dishes — books are a PRIMARY pool, not an afterthought.** The
  user explicitly wants way more book recipes. Feature a **"book of the week"**
  (rotate so the whole shelf gets sampled — favor a neglected one) *and* pull an
  extra book pick or two from elsewhere on the shelf. Add them as **title
  placeholders** and scan on demand, so you can lean on books heavily without
  scanning everything up front — the library is huge (~1,300 catalogued across 6
  books, only Meathead scanned), so there are years of dinners here. The
  Mediterranean (ATK, 408) and Italian books are loved-cuisine goldmines.
- **1–2 Paprika uncooked** (unrated) — still a good fresh-to-you pool (~160), but
  lighter now that books are weighted up.
- **1–2 new web** picks from `preferredSites` — discovery that grows the DB.
- **~1 redo every other week** — a loved older recipe (history rating ≥4) for
  comfort. Not every week; respect `avoidRepeatWithinDays`.

Within that blend, also hit the standing targets:

- **Rotate across the Mediterranean (as of 2026-11-02).** Don't repeat one cuisine
  twice in a week: mix Italian, Greek, Spanish, Levantine, Turkish, North African
  and Provençal. (This replaced the old "~2 Asian dinners/week" target; Asian sites
  like thewoksoflife, justonecookbook and maangchi are paused, not removed.)
- Spread proteins/cuisines and respect all `proteinRules` + time budgets. Label
  each pick's pool when you present the plan so the balance is visible.

Targets, not quotas — flex for holidays, travel weeks, or a specific request.

## Cookbooks (the user's physical books)

The user owns physical cookbooks, catalogued in `data/cookbooks/*.json` (e.g.
`meathead.json`, `foodlab.json`). These are **a reference layer for you** — the
CLI does *not* read them. Each file lists the book's recipes as
`{title, page, chapter}`, sometimes with `fitsMenu`/`flag` hints, and — once a
page has been scanned — a `captured` block (`ingredients`, ordered `steps`,
mined `tips`, `makes`) and `scanned: true`.

Use them as a **third sourcing pool** alongside redos/history and web search.
When designing a week, scan the catalogs for recipes that fit the user's config
(cuisine, `proteinRules`, time, dislikes — the `flag` fields mark
broccoli/bean-heavy items). Cookbook recipes also **sidestep the site-blocking
problem** (nothing to fetch), so they're reliable picks.

To put a cookbook recipe on a menu — **plan by title now, scan on demand later.**
Scanning every book up front is a ton of work, so don't. Two stages:

1. **Placeholder now (no scan).** Add it as a normal meal with
   `source: "Book Title (Author) — p.NNN"` and **no `url`**. Set
   `cuisine`/`protein`/`role`/`active` from the title + catalog entry — these are
   categorization (so the balance + time checks still work), not fabricated
   ingredients. Leave `ingredients: []` and add the tag **`"needs-scan"`**. If the
   catalog already has a `captured` block, use it and skip the placeholder.
2. **Scan on demand, before that week's shopping/cooking.** Ask the user to scan
   the specific page(s), capture the real `ingredients`/`method` into the meal,
   **and** store the `captured` block back in the catalog (reusable forever). Then
   re-run `cookwhat shopping` so the list is complete.
   - **Capture the method as ordered `steps[]` (in sequence), not a run-on
     blob, and mine `tips[]`** from the book's own headnote/sidebar/why-it-works
     (dry-brine timing, doneness cues, technique). The cookbook page renders
     numbered Steps + a "Tips & Tricks" section from these. These are mined from
     real content — distinct from the auto-generated `ai` block below.
   - **Also generate the `ai` block** (cliffNotes + keyTips) yourself, the same
     way you now do for web fetches — book recipes were coming through with
     `ai: null` and looked thin next to fetched ones. Write the block directly
     onto the detail (no API call — `analyzeWithAI` is the paid Haiku fallback,
     not your path). The book's *full* step-by-step lives in the physical book;
     the captured `method` is a faithful summary for shopping/planning, and the
     tips add the technique guidance — don't pad the steps with invented detail.

Rules for the workflow:
- **Never fabricate ingredients** from a title or memory — a placeholder carries
  *no* ingredients until scanned. (Cuisine/protein from the title is fine;
  inventing an ingredient list is not.)
- A `needs-scan` placeholder contributes **nothing to the shopping list.** When
  you generate shopping for a week, first check for `needs-scan` meals and tell
  the user exactly which book pages to scan — those items are missing until then.
- Find what's pending: grep menus for cookbook meals (no `sourceUrl`) whose
  `ingredients` is empty, or that carry the `needs-scan` tag.
- `plan check` emits a benign `⚠ "…" has no source URL` for cookbook dishes —
  expected, **not** a blocker; don't "fix" it with a fake URL. `recipe fetch`
  skips no-URL meals automatically.
- Catalogs come from a book's table of contents; transcribing titles + page
  numbers is fine, but a recipe's ingredient list/method is only recorded from an
  actual scan of that page.
- **Book progress tally.** Catalog entries carry `cooked: true` +
  `cookedOn: "YYYY-MM-DD"` once the user has actually cooked that recipe. When a
  book recipe gets cooked, set the flag and show the updated per-chapter
  standings (count `cooked`/total grouped by `chapter`). Baseline reviewed with
  the user 2026-09-08: pre-baseline cooks count only once the user confirms
  them. Confirmed so far in the ATK Mediterranean: alla Diavola (p.299, wk
  6/28), Greek-Style Shrimp with Tomatoes and Feta (p.269, 6/26 + repeat wk
  7/19), Spanish-Style Braised Chicken and Almonds (p.295, 6/27), and the
  Sunday 9/6 dinner (za'atar chicken p.298 + its two sides).

## Recipe tips (the `ai` block) — mine the prose, not the card

The valuable part of `ai` is **`keyTips`**: the prep/technique details an author
buries in the **article prose** (headnote, "why this works", notes) that never
make it into the recipe card. `cliffNotes` is just a nice-to-have summary.

- **You (Claude) write the `ai` block — it's your job, not the CLI's.** A plain
  `recipe fetch` no longer auto-annotates: it scrapes the card and leaves
  `ai: null` for you to fill in. To do it well, read the **source prose**:
  WebFetch the recipe URL and pull the tips/notes that aren't in the steps, then
  write `{cliffNotes, keyTips}` onto the recipe detail. This is free and better
  than the fallback.
- The paid `analyzeWithAI` (a headless Haiku call, `ANTHROPIC_API_KEY`) only
  sees the recipe's ingredients + steps, so its tips are *inferences from the
  card* — useful, but **not the author's actual advice**. It now runs *only* on
  `recipe fetch --all` (headless batch, no Claude in the loop) or an explicit
  `--ai`. Don't reach for it when you're in the loop — do the prose-mining above.
- **Paywall/bot reality:** open sites (themediterraneandish, Just One Cookbook, Woks of Life,
  nomnompaleo, Hey Grill Hey, isabeleats, lidiasitaly, pinchofyum) fetch fine;
  **NYT, Serious Eats, Bon Appétit, Epicurious — and also thekitchn, maangchi,
  smittenkitchen — block the fetcher** — for those, fall back to
  card-inference or ask the user to paste the article text. (~40% of the Paprika
  set is fetchable, ~60% blocked.)
- **Cloud-session fetching (tested 2026-11-01):** the WebFetch tool may fail with
  ENOTFOUND even for allowed domains, but `curl` from Bash works. Use curl's
  **default user agent** (a fake browser UA trips Cloudflare 403s) and pull the
  recipe card from the page's JSON-LD (`application/ld+json`, `@type: Recipe`).
  Working: nomnompaleo, iheartumami, paleorunningmomma, thedefineddish,
  downshiftology, wholesomelicious, isabeleats, themediterraneandish,
  thewoksoflife, smittenkitchen, heygrillhey, the-pasta-project, pardonyourfrench.
  Still 403: justonecookbook, maangchi, thekitchn.
- **Cookbook scans** have no web page — the book's equivalent is its **headnote /
  "why this works"** (ATK books are full of these). Capture that text when
  scanning and mine *it*; otherwise tips are only inferred from the method.
- Practical default: **do this on-demand** — upgrade a recipe's tips when it
  lands on a menu (you'll actually cook it), not by brute-forcing the whole DB.

## Heart-health (cholesterol / LDL-conscious)

The household has **high total cholesterol and high LDL** (flagged 2026-06), so
**lean the weekly menus heart-healthy** — without making them sad. This is a
*soft* lean layered on top of the existing rules; guest/celebration nights (the
ribs, a birthday steak) still flex — just don't stack the rich ones.

- **Make the big offenders infrequent, not weekly — the user loves them but
  wants them dialed back to occasional/special-occasion:**
  - **Red meat** — aim for **0–1 nights**, and not every week (the `redMeatMax`
    of 1 is a ceiling, not a target). Guest/celebration steak or ribs still fine.
    (A 2-day paleo experiment in Nov 2026 raised this; it's rolled back.)
  - **Processed/cured meats** (bacon, sausage, corned beef, deli, pancetta,
    chorizo) — **minimize**; use as a small accent at most, not the centerpiece.
  - **Deep-fried foods** — **occasional treat.** Default to the lighter build:
    **air-fryer, oven-"fried," or pan-seared in olive oil** to keep the crunch
    without the deep-fry fat. (Fried chicken, katsu, fries → oven/air-fryer
    versions.)
- **Cap saturated fat generally.** Go easy on butter/cream/heavy-cheese dishes
  and coconut/palm. At most ~1–2 rich nights a week, spread out. When a week is
  stacking saturated fat / red meat / fried, **say so and offer lighter swaps.**
- **Favor unsaturated fats:** olive oil as the default fat, plus avocado, nuts,
  seeds. Zero trans fats (partially hydrogenated anything).
- **Omega-3 fish ~2×/week** (salmon, trout, sardines, mackerel) — dovetails with
  `seafoodMin` and the Mediterranean pattern.
- **Shellfish once or twice a month, not weekly (2026-11-21).** Shrimp, scallops,
  crab and lobster are naturally salty (8 oz shrimp ≈ 300 mg before any salt),
  so fish nights lean on salmon, trout and white fish (cod, snapper, sea bass,
  halibut; about 100–150 mg per 6 oz). When shrimp is on, plan 5–6 oz per person,
  skip the measured salt and let garlic, lemon, herbs and wine carry it.
- **Cod and salmon are his favorites (2026-12-06): "Love cod and salmon
  always."** Default fish nights to cod or salmon; repeating them week to week
  is welcome and doesn't count as a near-duplicate (vary the technique and
  sides instead). Skip halibut ("we don't want halibut"), and avoid fish his
  stores rarely carry, like snapper; if a recipe calls for another white fish,
  make it with cod.
- **Fiber from oats / whole grains / veg / fruit — NOT beans.** Normally you'd
  push legumes for LDL, but this user keeps bean use low, so get soluble fiber
  from oats, barley, farro, brown rice, quinoa, and lots of vegetables/fruit
  instead. (Whole grains over refined.)
- **Lean proteins & technique:** skinless poultry, fish, tofu; trim visible fat;
  roast/grill/steam/sauté in olive oil over deep-frying; use rich cheeses as an
  accent, not the main event.
- Already-aligned config: `nutrition.dairy: low`, `saturatedFat: low`,
  `cholesterolConscious: true`, `proteinRules.redMeatMaxPerWeek: 1`.
- Not medical advice — general heart-healthy eating; the user follows their
  doctor's guidance.

## Hard rules (never violate)

- Anything in `ingredients.allergies` or `ingredients.dislikes` → exclude
  entirely. Check recipe ingredients, not just titles.
- **Preparation-dependent preferences** (can't live in the flat `dislikes`
  list): **swordfish** — the user dislikes it *grilled* (we swapped grilled
  swordfish → trout once), but **likes it in a stew/braise** (e.g. Sicilian fish
  stew is fine). So don't blanket-ban swordfish; just avoid grilling it.
- Stay within `proteinRules` (e.g. `redMeatMaxPerWeek`). `plan check` enforces
  these; a failing check blocks `plan set`.
- **Carb variety — rice (`carbRules`).** Rice as the dinner carb is capped at
  **3 nights/week** (soft); **4 is allowed only if they're not all plain white
  rice** — mix in brown/fried/pilaf for the 4th, or 4-all-white is a ✗. **Never
  rice 3 days in a row.** **Risotto is exempt** — it's its own (loved) dish, not
  "another night of rice," so it doesn't count toward the cap *or* break-the-run.
  `plan check` enforces this (rice detection is heuristic, scanning dinner
  dishes' titles + ingredients); when you design a week, vary the starch so it
  isn't white rice night after night.
- Use only `preferredSites` unless the user asks otherwise; never use
  `avoidSites`.
- Real URLs only — **except** recipes sourced from the user's catalogued
  cookbooks, which use `source: "Book (Author) — p.NNN"` and no URL (see
  Cookbooks above). Never fabricate a URL or cookbook ingredient data.

## Conventions

- **Sunday is pool night (as of 2026-09): treat Sun as a QUICK night** — weeknight
  time budget, no project cooking. **Saturday is the project-cooking day.**
- **Guest Jody can't eat salad** (noted 2026-09) — on Jody nights, skip salads;
  pick a cooked veg or none at all.
- **Guest Rick is allergic to all seafood** (noted 2026-10) — fish and shellfish,
  and hidden sources too: anchovy, fish sauce, oyster sauce, Worcestershire,
  shrimp paste, dashi. Not picky otherwise; the user likes to make him something
  special.
- **Wife can't have cheese at all (noted 2026-11; supersedes the low-cheese note below).** No cheese add-ons in her "For her" options, and no cheese garnish on shared dishes.
- **Wife is going low-cheese (noted 2026-09)** — beyond the existing dairy:low
  lean: keep cheese OUT of the pot where possible and serve it as a table-side
  garnish so portions are dosed individually (worked for the feta orzo). Cheese-
  centerpiece dishes only on request.
- **Keep chile heat LOW — the user's wife is heat-sensitive** (noted 2026-09).
  Build spicy dishes mild (seed/reduce chiles, halve gochugaru/cayenne-type
  amounts) and serve hot condiments (zhoug, harissa, chili crisps, hot salsas)
  **on the side** so each person doses their own. Warm spice (cumin, cinnamon,
  smoked paprika) is fine — it's capsaicin heat to watch.
- Run the CLI as `node bin/cookwhat.js <...>` (or `cookwhat` if linked).
- A "week" is keyed by its Sunday; pass any date in the week.
- Data lives in `data/` and is committed so history survives. After meaningful
  changes (a set menu, new ratings), offer to commit.
- Keep replies concise: show the plan as a compact table, then the rule-check
  result.
