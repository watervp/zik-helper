---
name: cost-a-dish
description: Works out what a restaurant dish costs per plate and its food cost percent, using the dishes and prices saved in Menu Profit. Use when a restaurant owner or chef asks what a dish costs, wants to add or change a dish in Menu Profit, or asks which dishes have the highest food cost. Not for home recipes or nutrition.
---

# Cost a dish

Use the Menu Profit tools for every number. Do not work out costs in your head.

## Steps

1. Check whether the dish is already saved with `list_dishes`. If it is, use it.
2. For a new dish, collect what one portion contains: each ingredient, its amount and unit. Also ask for the menu price and portions sold a month, in the same single question. Both can be left out.
3. Amounts are after trimming. If something is peeled, boned or trimmed, ask what share is left, or suggest a usual share and say it is a guess.
4. Save it with `create_dish`. Use the same product name that `list_products` already has, so one price covers every dish.
5. If prices are missing, ask for them once, together. Ask whether they include VAT. Save them with `record_prices`.

## The answer

Lead with the cost per plate and the food cost percent. Then name the one or two ingredients that cost the most. Say that costs are before VAT, and that food cost compares them with the menu price without VAT.

If a price is still missing, say which one, and do not give a total as if it were complete.

Don't call a food cost good or bad by a fixed rule. Kitchens differ, so compare it with the restaurant's own dishes or its own target.

## Care

- Ask before replacing a saved ingredient list or deleting a dish.
- Never change a recipe or suggest a lower quality ingredient unless the person asks for it.
- If a tool says something isn't in the person's plan, tell them that once, plainly, and carry on with what is available.
