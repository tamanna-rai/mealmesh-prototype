# MealMesh 🍜

**A connected food ecosystem for people, places & businesses**

Interactive prototype for **Food for Thought 2.0** — built as an orchestration layer concept for Swiggy.

---

## Live demo

Live prototype (after enabling GitHub Pages):

```
https://tamanna-rai.github.io/mealmesh-prototype/
```

| File | What it is |
|------|------------|
| [index.html](index.html) | **Fun prototype** — playful UI, animations, Preference Bridge + Dietary Guard |
| [classic.html](classic.html) | Cleaner product-style prototype |
| [MealMesh_Pitch_Deck.pptx](MealMesh_Pitch_Deck.pptx) | 7-slide pitch deck |

---

## What MealMesh does

Most food apps treat every order as a single transaction:

> Person → Restaurant → Order → Delivery

Real life is messier — groups, budgets, allergies, different experience preferences (delivery vs dine-in vs groceries).

**MealMesh** sits on top of existing services and:

1. **Meal Intent** — understands context, people, constraints  
2. **Meal Match** — finds shared + individual options without forcing majority rule  
3. **Experience Connect** — routes to delivery, dine-in, or groceries  
4. **Supply Sync** — demand signals for restaurants & delivery partners  

### Flagship features in the prototype

- **Preference Bridge** — optimises for the group while preserving individual choice  
- **Dietary Guard** — never claims a dish is allergy-safe just because a menu omits an allergen; unverified data is flagged  

---

## How to run locally

No build step. Just open the HTML:

```bash
# Option A — double-click index.html in your browser

# Option B — local server (cleaner)
npx serve .
# or
python3 -m http.server 8080
```

Then open `http://localhost:8080`

---

## Put this on GitHub + get a public link

### 1. Create a new repository

1. Go to [github.com/new](https://github.com/new)
2. Repository name: `mealmesh-prototype` (or any name)
3. Set to **Public**
4. **Do not** add a README (we already have one)
5. Click **Create repository**

### 2. Push these files

In a terminal, from this folder:

```bash
git init
git add .
git commit -m "MealMesh interactive prototype + pitch deck"
git branch -M main
git remote add origin https://github.com/tamanna-rai/mealmesh-prototype.git
git push -u origin main
```

### 3. Enable GitHub Pages (free public link)

1. Open the repo on GitHub  
2. **Settings** → **Pages** (left sidebar)  
3. Under **Source**, choose **Deploy from a branch**  
4. Branch: `main` · Folder: `/ (root)`  
5. Click **Save**

After 1–2 minutes your live link will be:

```
https://tamanna-rai.github.io/mealmesh-prototype/
```

That link opens the fun prototype (`index.html`) automatically.

---

## Prototype flow

1. **Situation** — campus, office, home, hangout…  
2. **Who's eating** — add people, budgets, diets, allergies, cuisine leanings  
3. **Experience** — delivery / dine-in / groceries / surprise  
4. **Matches** — Preference Bridge + Dietary Guard results with trade-offs  
5. **Handoff** — simulated deep-link to Swiggy Food / Instamart / Dineout  

Default demo crew: Aarav, Priya, Rohan, Meera (conflicting constraints on purpose).

---

## Note

Recommendations are **simulated** for the competition demo. Not connected to live Swiggy APIs or restaurant data.
