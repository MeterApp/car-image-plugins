---
name: car-image
description: Show an existing public vehicle catalog preview in Claude. Use when a user wants to see a catalog example of a specific make, model and year or compare images already available in the catalog.
---

# Show a published catalog preview

Look up the requested vehicle with the `vehicle-catalog` skill. Use the returned vehicle ID in `preview_car_image`. Pass an angle or color when the user requested it.

Show the returned public preview URL or image with the catalog make, model, year, angle and color. Describe the preview as representative of the catalog vehicle. When the requested preview is unavailable, report that and offer the vehicle's catalog page or the stored previews listed in the result.
