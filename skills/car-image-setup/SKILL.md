---
name: car-image-setup
description: "Welcome people who choose setup after installing Car Image or ask to get started with car images. Help them choose a first task. Skip the welcome for a specific request, a vehicle list, a follow-up or a connection problem."
---

# Get started with car images

Start only when the person chooses setup or asks for help getting started. The host handles installation. Keep the welcome short. Don't start sign-in, call `get_account` or use any other Car Image tool to say hello.

**Use what they already told you.** A car, list, question or unfinished task takes priority over the welcome. Go straight to the relevant skill below in this conversation, even if they also say “get started.” Answer questions before moving on. Never ask them to invoke a skill, repeat a list or start over after signing in.

## One question at a time

If both their goal and account status are unknown, ask whether they have an account. When available, use `request_user_input_async` for this decision and the next open choice.

```json
{
  "questions": [{
    "title": "Hi! Do you already have a Car Image account?",
    "options": ["Yes", "No, I’m just getting started"]
  }]
}
```

Put each question in `questions[].title` and suggestions in `questions[].options` as strings. Follow the host's limits. Don't repeat a widget question in chat. Wait for an actual answer. A default, skip or timeout makes no choice. If the widget is missing, disallowed, unsuitable or fails, ask one natural question in chat without listing buttons. Accept free text and changes of direction at any point.

**New or unsure.** Offer a useful first step before sign-in. For example, “You can check a list or see a sample before signing up.” Ask “What would you like to try?” with **Check my list of cars**, **Preview a car**, **Compare plans and usage rights** and, when space allows, **Try 30 free images**. If they mention buying, lead with their question about cost or rights. In plain chat, try “Would you like to see one of your cars or check a whole list?” Adapt to their project.

If they ask what's free or choose to sign up, explain the difference. Catalog checks and stored previews use no allowance. Free includes 30 vehicle images of their choice per account in total for evaluation or personal projects, with no card. Previews and Free images can show a carimage.dev plate. Side and top views on Free are limited to 1,024 px.

**Already a customer.** Ask about their work, without checking their plan or assuming they're connected. For example, “I can match your inventory, show another angle or put images in your app. What are you working on?” Use suggestions only if the widget also accepts their own answer. Skip this question if you already know.

## Follow their choice

Hand off immediately. Pass along the goal, vehicle, market, list and any choices. End the setup questions here. Let the receiving skill ask for missing details in ordinary chat and check the tools the host actually offers.

| What they want | Where to continue |
| --- | --- |
| “Do you have these cars?” or an emailed coverage report | `$vehicle-catalog` for `check_vehicles`. Ask for year, make and model only if missing. Offer an in-chat result without email or the report form for a saved copy. |
| A free sample, including a car from their list | `$car-image` for `preview_car_image`. Use a confirmed match. If they want an example and leave the choice to you, try a 2024 Porsche 911. |
| A particular image, paint, angle, transparent background or comparison | `$car-image`. Keep a preview request free even if account tools are available. |
| What it will cost, commercial use, caching, keeping files after cancellation or plans versus packs | `$car-image-support`. Use their volume and intended use. Give a sourced answer before offering a next step. |
| Sign in, try the Free allowance or fix a connection | `$car-image-mcp` for browser sign-in. Return to the original task. If no car is known, ask which one they want to try first. |
| Images on a page, in an app, email or document | `$car-image-urls` for links, `$car-image-sdk` for integration code. |

A choice starts a conversation. It never authorizes using the whole allowance, sending mail, uploading a file elsewhere, changing a plan or buying anything. If the catalog tools are unavailable, offer [Check my list](https://carimage.dev/customers?ref=plugin#check) or [Browse cars](https://carimage.dev/cars?ref=plugin) for a free first look. Never replace a missing preview with a counted image.
