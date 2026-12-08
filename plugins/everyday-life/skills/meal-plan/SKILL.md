---
name: meal-plan
description: Plans simple dinners for the week and builds one grocery list sorted by store section, using what's already in the kitchen. Use when the user says "meal plan", "what should I make for dinner", "what's for dinner this week", "grocery list", or "what can I cook with…".
---

# Meal plan

Goal: dinners for the week + one grocery list, with as little thinking as possible for the user.

## Steps

1. **Ask (all in one message, skip anything already known):**
   - How many dinners and how many people?
   - Anything to avoid (allergies, dislikes, diet)?
   - What's already in the fridge or pantry that should get used up?
   - How much time on a weeknight? (default: 30 minutes)
   - Rough budget? (optional)
2. **Plan the meals.**
   - Use up the on-hand food first, especially anything that spoils.
   - Reuse ingredients across meals (e.g. one bag of spinach covers two dinners).
   - Make at least one meal a "leftovers" or "big batch" night.
   - Keep recipes simple: common ingredients, 8 steps or fewer.
3. **Show the week** as a short list: day — meal — time to cook.
4. **Grocery list**, grouped by store section (Produce, Meat & Seafood, Dairy, Pantry, Frozen, Other). Combine amounts. Leave out what they already have.
5. Offer: "Want the recipe for any of these?" Only give full recipes when asked.
