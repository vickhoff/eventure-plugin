---
name: plan-event
description: Plan a private event in Eventure and save it as a draft. Use when the user wants to host, plan or invite people to a party, dinner, birthday, crayfish party, housewarming or similar, wants to finish an Eventure draft, or wants a list of what guests can bring. Also in Swedish and Norwegian, such as "planera en fest", "ordna kalas", "bjuda in till middag" or "planlegge en fest".
---

# Plan an event in Eventure

Take the host from an idea to a draft in Eventure that they only need to look over and publish. Answer in the language the host writes in. Write the event texts in that language too, unless they ask for another.

If the Eventure tools are missing or ask for sign-in, tell the host to connect Eventure under the plugin's connectors. They need an Eventure account with a verified email, which is free at https://eventure.nu.

## 1. Find out what is missing

Use what the host has already said. If they might mean an event that exists, look in `list_events` first, so that you do not make a second draft of the same party.

A draft needs only a title. Date, start time and place can wait. Ask for what is missing in one message, not one question at a time, and suggest a title yourself.

- Never guess a start time. Ask, or leave the time out.
- If the host gives a weekday without a date, work out the date and say it back.
- A party that ends after midnight ends on the next day.
- All times are in Swedish time (Europe/Stockholm).

## 2. Write the invitation

Show the title, time, place and description together and ask if they are right. A good description:

- is two to five short sentences in the host's own tone
- says what the occasion is and what will happen
- says what guests need to know, such as dress code, parking, children or gifts, only if the host has mentioned it
- does not repeat the time and place, which the page already shows
- is plain text, without headings or other formatting

Do not make up facts to fill it out.

## 3. Save the draft

When the host says yes, call `create_draft_event`, or `update_event` for a draft that exists. `update_event` replaces the whole description, so send the full text.

Then tell the host the weekday, date and time from the answer, not from your own calculation. If the answer has `ask_the_host`, ask that question and save again.

## 4. Offer a list of things to bring

If it suits the event, suggest one list of what guests can bring or do. Fit it to the number of guests and leave out what the host will handle. Five to ten items is usually enough.

- Give each item a short, concrete name that one person can take, such as "Potato salad" or "Speaker". Split large things, such as "Ice, 2 bags" and "Soft drinks".
- Show the list, wait for a yes, then save it with `create_post` and `list_items`.
- Guests choose items themselves. You cannot assign them.

## 5. Hand over

Give the host the link to the draft, and say what is left for them to do in Eventure:

1. Pick the address from the suggestions, and choose a theme.
2. Publish.
3. Invite the guests by link or email.

The draft is not visible to guests until the host publishes it. Never say that the invitation is sent.

## Limits

You cannot publish, invite, email, cancel or delete. When the host asks for one of these, give them the link to the event, where they can do it.
