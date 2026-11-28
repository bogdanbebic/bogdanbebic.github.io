# Bogdan Bebić

I am a Software Engineer at Microsoft working on the data that powers the internals of Azure Capacity systems.
My work focuses on large-scale datasets and the systems used to measure and improve data quality at scale.

Before that, I was building Bing Maps in the Data team, and I was also building the internals of the Microsoft Fabric big data platform.

## Public Speaking

### When the Codebase Lies: Using AI Agents on a System Nobody Fully Understands

📍 Belgrade, Serbia 🇷🇸

**Event:**  
Data Science Conference 2026 ([link](https://datasciconference.com/agenda/index.html#nov-25-room-a-sheet-15))

**Abstract:**  
Azure Capacity engineering operates at a scale where no human team can hold the full system in their head. Hundreds of Power BI reports. Dozens of data pipelines. Years of accumulated environment drift between what's live in production and what is in the code repository. Nobody knows which reports are used. Nobody knows which pipelines would break if a schema changed.

This talk is about how we used AI agents to make the complexity navigable. We connected MCP servers so agents can see live dashboards deployments and evaluate against our codebase to surface environment drift and usage dead zones, eliminating the reports nobody reads and the pipelines nobody depends on.

The talk also focuses on the design decisions: how to structure tool access when the source of truth is split across deployment state and version control, and what incident response looks like when an agent queries the real system rather than documentation which does not reflect the live state.

### Beyond the Dataset: Why Overture's Schema Matters

📍 Florence, Italy 🇮🇹

**Event:**  
Overture Maps Foundation 2026 Member Summit ([link](https://overturesummit2026.sched.com/event/2I5y4/beyond-the-dataset-why-overtures-schema-matters-bogdan-bebic-microsoft?iframe=no&w=100%&sidebar=yes&bg=no))

**Abstract:**  
In the AI era, data usability matters as much as data quality.
At Bing Maps, we've learned that Overture's most lasting contribution to the Addresses theme may be its schema, not its rows.
This talk shares lessons from our ongoing journey: escaping closed-ecosystem formats, adopting TomTom Orbis Maps address data, migrating our pipelines toward GeoParquet and Overture-aligned schemas, and starting conversations about format convergence.
The work is not finished — but the direction is clear, and the early wins are already tangible.  
[Deck](https://docs.google.com/presentation/d/1STo7RTcych7NCqUTdxuNN7BV8H_OVOJx/edit?usp=drivesdk&ouid=108828850791810566423&rtpof=true&sd=true)

## Blogs

I wrote a blog post for the official Bing blogs page:

[Bing Maps Blogs - Bing Maps Goes Global with TomTom Orbis Addresses](https://web.archive.org/web/20260402071753/https://blogs.bing.com/maps/2026-03/Bing-Maps-Goes-Global-with-Tomtom-Orbis-Addresses)
