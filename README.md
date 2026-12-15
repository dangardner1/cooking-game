# Cooking with Rose, Maddie & Pearl

A cooking game for young kids, made for tablets. Rose, Maddie and Pearl help the player cook 12 recipes in four categories: desserts, appetizers, main dishes and snacks.

**Play it:** https://cooking-game-theta.vercel.app

<p>
  <img src="images/rose.png" alt="Rose" width="260">
  <img src="images/maddie.png" alt="Maddie" width="260">
  <img src="images/pearl.png" alt="Pearl" width="260">
</p>

## How it plays

1. Pick a category, then a recipe.
2. Follow each step as the girls take turns giving the instruction:
   - **Add:** tap ingredients to drop them into the bowl, pot or plate.
   - **Tap:** tap again and again to stir, chop, shake or squeeze.
   - **Cook:** press Start and watch the oven or stove.
   - **Decorate:** tap toppings onto the dish, then press Done.
3. Every finished recipe earns 3 stars. There is no way to lose.

Stars are saved in the browser on that device.

## Recipes

| Desserts | Appetizers | Main dishes | Snacks |
|---|---|---|---|
| Rainbow Cupcakes | Mini Pizza Bites | Spaghetti & Meatballs | Party Popcorn |
| Chocolate Chip Cookies | Cheese & Cracker Plate | Yummy Tacos | Fruit Kabobs |
| Ice Cream Sundae | Veggie Cups & Dip | Burger Stack | Ants on a Log |

## Files

- `index.html`: the whole game (HTML, CSS and JavaScript, no build step).
- `images/`: portraits of Rose, Maddie and Pearl. If a picture is missing, the game draws a simple stand-in face.
- `image-prompts.md`: the AI prompts used to make the portraits. Use them to make new ones.

## Run it locally

Open `index.html` in a browser. Nothing to install.

## Change things

- **Recipes:** edit the `CATS` list in `index.html`. Each recipe is a name, a dish emoji and a list of steps built with `add`, `tap`, `cook` and `deco`.
- **Girls' pictures:** replace `images/rose.png`, `images/maddie.png` or `images/pearl.png` (`.jpg` also works).

## Deploy

The repo is connected to Vercel, so every push to `main` updates the live site.
