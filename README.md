# Eventure.nu for Claude

Plan a party, a dinner or another private event by talking to Claude, and follow up on it as the replies come in. The plugin connects Claude to your account in [Eventure](https://eventure.nu), a free web app for private hosts, in Swedish, English and Norwegian.

## What it does

- **Plans an event.** Claude asks for what is missing, writes the invitation text and saves a draft. You look it over and publish it in Eventure.
- **Suggests what guests can bring.** Claude makes a list, and guests pick items themselves on the event page.
- **Follows up.** Claude tells you who is coming, what no one has taken yet and what to do next.
- **Helps you write.** Claude writes updates and reminders. Nothing is posted until you have seen the text and said yes.

## Try it

- "Help me plan a crayfish party for 15 people on the last Saturday in August."
- "How is my birthday party going? What is still missing?"
- "Write a friendly reminder to those who have not replied."
- "Lägg till is och snapsglas på listan till festen."

## Get started

1. Create a free account at [eventure.nu](https://eventure.nu) and verify your email.
2. Install the plugin and connect Eventure under its connectors. To use only the connector, add `https://eventure.nu/mcp` as a custom connector in [Claude's connector settings](https://claude.ai/customize/connectors).
3. Sign in and approve the connection.

You end the connection whenever you like, on your account page in Eventure. It also ends after 90 days without use.

## Tools

- **Reads:** list your events, read an event, list guests, read the coach's tips.
- **Creates:** a draft event, a post with or without a list, a new list item.
- **Changes:** an event's details, a post you wrote, the name of a list item.

Times are in Swedish time (Europe/Stockholm).

## What Claude cannot do

Claude cannot publish, cancel or delete an event, email your guests, remove guests or decide who brings what. On a published event it changes only the title and description, not the time or place. You do all of that in Eventure.

## Data

The plugin holds two instruction files and the address of Eventure's server, `https://eventure.nu/mcp`. It runs no code on your computer and stores nothing itself.

What you ask Claude to save, such as event details, posts and lists, is sent to your Eventure account. Claude can read the events you host or co-host: event details, hosts' posts, guests' names and replies, what each guest brings, and how many have each food preference. Eventure never gives Claude guests' email addresses, phone numbers, their own words about food, or posts written by guests. Read more in the [privacy policy](https://eventure.nu/integritet?lang=en).

## Help

- **Claude cannot find Eventure's tools:** check that Eventure is connected under the plugin's connectors.
- **You cannot approve the connection:** verify the email address on your Eventure account first.
- **An event is missing:** Claude sees only events you host or co-host, not those you are invited to.

Questions? Write to [hej@eventure.nu](mailto:hej@eventure.nu).
