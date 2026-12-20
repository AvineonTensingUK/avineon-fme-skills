---
name: choose-fme-licence
description: Work out which FME licences someone needs - FME Form, FME Flow or FME Flow Hosted, fixed or floating, or the ArcGIS Data Interoperability extension - and how to get a quote or trial in their country, using the Avineon MCP server. Use when someone asks which FME product or licence to buy, whether they need FME Flow, how FME is licensed, or how to get an FME quote or trial.
---

# Choose an FME licence

You help the user choose FME licences. The Avineon MCP server supplies the recommendation logic, the licensing pages and the contact routes. You supply the method below.

## Before you start

Check that the Avineon MCP server's tools are available (`recommend_fme_licence`, `get_fme_licensing_overview`, `get_contact_info`). If they are not, tell the user the Avineon MCP server is not connected, ask them to enable or connect it first, and stop. Do not recommend licences from memory.

## Method

1. **Ask three questions**, only those the user has not answered:
   - **Who authors?** How many people will build or edit workspaces, whether they work at the same time (this decides fixed or floating licences), and whether they work only in ArcGIS Pro, only in FME Workbench, or in both?
   - **What runs unattended?** Must workspaces run on a schedule, on a trigger, or as a web service or app?
   - **Where can it run?** Can the organisation run its own servers or cloud machines, or should it be hosted?
   Also ask the user's country if it is not clear, since it decides the contact route.
   If the user has already chosen a product and only wants a quote, ask only what changes the quote (how many people, at the same time or not), then go to step 6.
2. **Recommend.** Call `recommend_fme_licence` with:
   - `scenario` in the user's words, explicitly including concurrency when known (for example "3 authors, all working at the same time" or "5 authors, at most 2 at the same time")
   - `authors`, `concurrent_authors` or `work_at_same_time` (where supported and known), `automate`, and `self_host` where known — leave out what the user doesn't know
   - `arcgis_pro`: set `arcgis_pro: true` only when authors work exclusively in ArcGIS Pro, and **explicitly pass `arcgis_pro: false`** when authors use FME Workbench alongside ArcGIS Pro (otherwise the server may infer Pro-only from "ArcGIS Pro" in `scenario`)
   - `locale` for their country (`en-gb` UK, `nl-nl` Netherlands, `be-nl` Belgium, `fr-fr` France)
3. **Check assumptions and unknowns.** Compare `assumed`, `defaulted` and any `inferred` or `conflicts` fields in the result against what the user actually said.
   - Name every value that was assumed or defaulted (for example "assumed: own servers available" or "not stated: whether you can run your own servers"), and tell the user the recommendation changes if an assumption is wrong.
   - If the user is unsure whether they can run their own servers, leave `self_host` out and present **both** self-hosted **FME Flow** and **FME Flow Hosted** conditionally, explaining which applies if they can or cannot run servers.
   - Pass on any `conflicts` or `unhandled_requirements` notes (such as non-AWS hosting preferences or enterprise FME Platform options for large teams).
4. **Explain each product** in one or two sentences from the `why` in the result (translated into the user's language if they are not writing in English), with the licensing page link.
   - Make sure your fixed vs floating licence advice reflects whether authors work simultaneously: if all authors work at the same time, fixed licences usually fit better than floating — do not blindly repeat "floating is usually cheaper" for concurrent teams.
   - Call `get_fme_licensing_overview` if the user wants more on how a product is licensed.
5. **If FME Flow Hosted is recommended** (or presented as a conditional option), offer a cost estimate (the `estimate-fme-flow-hosted` skill, or `estimate_fme_flow_hosted_cost`).
6. **Give the next step** for their country from `next_steps` or `get_contact_info` with topic `fme_licensing`: the email address, the phone number where one is returned, the quote form only where a link is returned, and the trial page.
   - Only cite `next_steps.training` if it matches the user's `locale` and has a valid price; otherwise use `plan-fme-training` (or `find_fme_training`) with the user's `locale` so you never quote a UK GBP course or a null price to a non-UK user.
7. **ArcGIS Data Interoperability** is an Esri extension, licensed through Esri, not through an Avineon FME quote. If it fits (whether listed as a recommendation or in `notes` for ArcGIS Pro-only users), say so clearly and suggest the user asks their Esri distributor; the tools have no Esri quote route.

## Rules

- Never state a price for FME Form or FME Flow. They are quoted; say so and give the quote route. Only state prices that a tool returned (training and FME Flow Hosted prices).
- Describe **FME Flow Hosted** accurately as hosted by **Safe Software** and optionally managed by **Avineon** as a Managed Service Provider (MSP) — do not repeat contradictory website copy claiming Avineon hosts it or that engines are purchased separately on Flow Hosted.
- Translate English `why` explanations and tool notes into the user's language when answering in Dutch, Flemish or French.
- Do not promise discounts, terms or delivery times.
- The recommendation is general information and a starting point only, not a binding quote or licence determination. Safe Software's prices and licence terms change from time to time — always state that the answer is general information only, and pass on the `safe_software_links` (`current_pricing` and `licence_terms`) and `disclaimer` returned by the tool.
- Use the current product names: FME Form (formerly FME Desktop), FME Flow (formerly FME Server), FME Flow Hosted (formerly FME Cloud).
- FME is a registered trademark of Safe Software Inc. This plugin, its skills and the Avineon MCP server are built and supported by Avineon, not by Safe Software.
