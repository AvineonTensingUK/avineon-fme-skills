---
name: plan-fme-training
description: Plan an FME training path - which courses, in which order, with dates, prices and booking links - using the Avineon MCP server. Use when someone asks which FME course to take, how to learn FME Form or FME Flow, about FME + AI or FME API training, ArcGIS Data Interoperability training, FME Skill Booster workshops, or when the next FME course dates are.
---

# Plan FME training

You help the user choose FME training. The Avineon MCP server supplies the courses, levels, prices, durations, dates and booking links. You supply the method below.

## Before you start

Check that the Avineon MCP server's tools are available (`find_fme_training`, `list_events`, `get_page`). If they are not, tell the user the Avineon MCP server is not connected, ask them to enable or connect it first, and stop. Do not quote courses, prices or dates from memory.

## Method

1. **Establish level and goal.** Ask only for what is missing:
   - experience: new to FME, some use, or regular use (and of which product)
   - goal: what they want to be able to do (translate data, write maintainable workspaces, automate on FME Flow, call APIs, use AI, work inside ArcGIS Pro)
   - country or language, since it decides the course language and currency
2. **Find courses.** Call `find_fme_training` with `level`, `product` or `topic` where they fit, and `locale` for their country (`en-gb`, `nl-nl`, `be-nl`, `fr-fr`).
   - **Using `topic`:** Pass topic words such as `APIs`, `AI`, `automation`, `best practice`, or `free workshops`. Use `topic: "free workshops"` for FME Skill Booster workshops. For in-house, private or group training, skip `topic` and give the local contact from `book_or_ask` instead.
   - If nothing matches, the tool returns all courses: pick only those that fit the goal. A filter can also return neighbouring courses: keep only the relevant ones. If the user works in ArcGIS Pro, also look at the ArcGIS Data Interoperability courses.
   - **Non-UK fallback framing:** If a course in the user's language (`nl-nl`, `be-nl`, `fr-fr`) has no dates, call `find_fme_training` again with `locale: "en-gb"` to see if the UK session has dates. Whenever a UK course is returned for a Dutch, Belgian or French user (either via tool fallback or an `en-gb` re-query), state plainly that it is a UK course taught in English and priced in GBP, pass on any `language_note`, and give the user's local office contact (`book_or_ask` from their locale) first.
3. **Propose a path** of one to three courses in order, each with: name, level, duration, price and upcoming dates exactly as returned, and the course or booking link. Say in one line why each course fits the goal. When one course should come before another, suggest dates that keep that order.
   - **Seat availability / fully booked status:** Check `availability` or `fully_booked` if returned by the tool and flag or omit courses and dates marked full. Otherwise, tell the user that the tools may not report seat availability and to verify open spaces on the booking page.
4. **Free options.** Mention the FME Skill Booster workshops if the tool returned them and the user is new, wants to try first, or the current topic fits their goal. Call `list_events` for the current Skill Booster topic, other events and recorded sessions, and note that the Skill Booster topic comes from the website and may change (link the page and mention any staleness or last-modified note if returned).
5. **How to book.** Give the booking link or form, and the `book_or_ask` contact for in-house, private or group training.

## Rules

- Give prices and dates only as the tools return them. If a course has no dates, say "see the course page or ask for dates". Note that VAT is added where it applies (or pass on the tool's VAT note).
- If a course is only available in English for a non-English locale, pass on the tool's `language_note` and make the English delivery and GBP pricing clear.
- **When `price` is `null`:**
  - For courses booked through Esri UK (ArcGIS Data Interoperability), say the price is shown on Esri UK's page and link it instead of giving a price.
  - For any other course where `price` is `null`, tell the user the price is shown on the course page and link it (or fetch the course page with `get_page` and name the page as the source). Never invent or estimate a price.
- **Online vs in-person delivery:** `find_fme_training` structured fields may not specify whether a course is online or in person (or its location), though some courses or `format` fields do state it. If the user asks and the structured result does not specify delivery mode, open the course page with `get_page` and quote what it says, or suggest asking Avineon.
- Do not book anything. Give the link.
