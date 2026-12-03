---
name: pika-credits
description: Use when a Pika tool says the user is out of credits or doesn't have enough for a run, or the user asks how to get more Pika credits.
---

# Credits

1. Say in one line what they have and what the run needs, from the quote or error.
2. In a personal workspace, link them to https://create.pika.art/subscription, where they can pick a plan or buy credits for their Pika account. If you have `show_billing`, call it as well. In a team workspace (the error or `get_account` says so), pass on what the error says instead: a team owner or admin adds team credits or raises the user's limit.
3. Offer a cheaper version where one exists: shorter, lower resolution, a lighter model, or fewer takes.
4. Don't run it again until they confirm they've added credits or their limit was raised; then quote it again with the same input and a fresh `request_id`.
