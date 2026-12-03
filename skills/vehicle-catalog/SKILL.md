---
name: vehicle-catalog
description: Look up a vehicle by make, model and year, compare candidate entries, find the years the public catalog carries, or check a list of up to 50 vehicle names.
---

# Look up a vehicle

- `resolve_vehicle` reads a name and returns the catalog match, confidence, and stable vehicle ID. Include the model year when the user supplied one.
- `search_vehicles` lists records by make, model and year. Use it when the user asks about available model years or when a name has multiple matches.
- `check_vehicles` checks up to 50 entries. Report matches, suggestions and misses.

Compare the returned year with the requested year. Ask before using an ambiguous match or a different year. If nothing matches, explain what the catalog lists. Use the returned ID with the `car-image` skill for an existing catalog preview.
