<img src="assets/icon.png" alt="Mirai Flights" width="72" height="72">

# Mirai Flights MCP server: private jet charter and empty leg search for AI assistants

Let Claude, ChatGPT, Cursor or any MCP client price a private jet charter, find discounted empty leg flights and hand the traveler a booking link, all from a chat. Free, hosted, no account or API key.

```text
https://mcp.mirai.flights/mcp
```

[Mirai Flights](https://mirai.flights) is a fully digital private aviation broker, launched in 2019 and used by clients from 45 countries in 2025. Travelers book a business jet on mirai.flights or in the Mirai app at a fixed price calculated at the time of booking.

## Why use it

- **Live charter prices.** A search asks operators about the exact route, date and group size and returns priced options by aircraft type, cheapest first, usually within seconds, with the operator discounts shown on mirai.flights.
- **Results you can see.** In Claude and ChatGPT, offers appear as the same cards as on mirai.flights: aircraft photos, prices and discounts, then a gallery, flight details and on-board amenities for the one you open, with a button to book it.
- **Empty legs up to 75% below the regular charter price.** One-way repositioning flights you can filter by route, dates, group size, price and aircraft class. Legs bookable now are priced for the exact group right in the list; on-request legs carry a guide price, and the traveler asks for offers through the link.
- **100+ aircraft models,** from light jets for short hops to heavy long-range jets.
- **From question to booking in one conversation.** The offer the traveler picks comes with a link that opens the same flight and price on mirai.flights or in the Mirai app.
- **Multi-leg trips.** Round trips and itineraries of up to five legs in one search.
- **Six languages, two currencies.** English, Russian, German, Spanish, Italian and French; prices in EUR or USD.

## Try it

Ask your assistant things like:

- "Find a private jet from Nice to London next Friday at noon for 4 people."
- "What does a heavy jet from Dubai to Geneva cost on 20 December for 8 passengers?"
- "Price a round trip Geneva → Mykonos on 3 July, back on 10 July, 6 passengers."
- "Any empty legs out of Miami this week for 2 people under $10,000?"
- "Найди частный самолёт из Ниццы в Женеву на завтра на троих."

## Install

No installation, no keys. Add the endpoint to your client:

| Client | How |
|---|---|
| **Claude** (claude.ai, Claude Desktop) | Customize → Connectors → **+ Add** → **Add custom connector**, enter `https://mcp.mirai.flights/mcp`, choose **No sign in**, then turn it on in a chat from **+** → Connectors. On Team and Enterprise plans an owner adds it under Organization settings → Connectors. |
| **ChatGPT** | Turn on Developer Mode (Settings → Apps & Connectors → Advanced), create a connector with the URL above and **No authentication**, then enable it in a chat from the **+** menu. Needs a paid plan. |
| **Claude Code** | `claude mcp add --transport http mirai-flights https://mcp.mirai.flights/mcp` |
| **Claude Code plugin** (server plus a skill that walks Claude through search and booking) | `claude plugin marketplace add MiraiFlights/mirai-flights-mcp`, then `claude plugin install mirai-flights@mirai-flights` |
| **Cursor** | Add `{ "mcpServers": { "mirai-flights": { "url": "https://mcp.mirai.flights/mcp" } } }` to `~/.cursor/mcp.json` |
| **VS Code** (GitHub Copilot) | `code --add-mcp '{"name":"mirai-flights","type":"http","url":"https://mcp.mirai.flights/mcp"}'` |
| **Any MCP client** | Streamable HTTP at the URL above, no authentication. |

## How a booking happens

1. **Find places.** `find_location` turns "Nice" or "LHR" into a city or airport reference. A city covers all its airports.
2. **Search.** `search_charter` prices the route; `search_empty_legs` lists matching empty legs.
3. **Pick.** The traveler chooses an option; `get_charter_option` or `get_empty_leg` returns its details and a booking link.
4. **Book.** The traveler opens the link and confirms the flight on mirai.flights or in the Mirai app.

The assistant never books or pays on the traveler's behalf.

## Interactive results

Clients that support MCP Apps, such as Claude and ChatGPT, show search results as an interactive view styled like mirai.flights:

- charter offers as cards with the aircraft photo, class, seats, price and discount, with filters by aircraft class and sorting by price or flight time; offers from operators that answer late fill in by themselves;
- empty legs as cards like the site's, with the route, dates, seats, price for the group and discount, **Instant** and **On request** badges, and tabs to switch between them;
- the details of an offer, with a photo gallery, flight details, on-board amenities and a **Book** button (**Request offers** for on-request legs).

The view follows the conversation language and works even where the client cannot call tools from it. Other clients get the data as text: the model reads the cheapest offers and the cheapest of each aircraft class, links each option's page instead of embedding pictures (most clients block external images), and the details tools attach the aircraft picture itself.

## Tools

| Tool | What it does |
|---|---|
| `find_location` | Finds cities and airports by name or IATA/ICAO code and returns a `ref` for each, best match first, with the match type. Says `not_found`, or `unsupported_airport` for a place Mirai Flights does not serve. Every other tool takes places as refs. |
| `search_charter` | Prices a charter route of 1–5 legs: local departure time, passengers, optional luggage and aircraft class. The first offers come back within seconds, sorted by price, with aircraft image, seats, passenger limit and discount; `complete: false` with `poll_after_ms` means more are coming. |
| `get_charter_results` | Collects the rest of a search that returned `complete: false`; until then an aircraft type may still get a cheaper offer. |
| `get_charter_option` | Details of the charter option the traveler picked: flight legs, photos, on-board amenities and its booking link. |
| `search_empty_legs` | Searches empty legs by route, dates, passengers, price, aircraft class and kind: `instant` (bookable now) or `on_request` (guide price, offers on request). All filters are optional; without a kind, `kind_counts` tells how many of each match. With passengers, bookable legs are priced for the group. |
| `get_empty_leg` | Details of one empty leg: the price for the group or the guide price, whether it can be booked now, its page and the link that books it or requests offers. |
| `list_aircraft_classes` | Aircraft classes (light, midsize, heavy and more) with example types, for filtering. |

## FAQ

**Is it free?** Yes. Searching is free and anonymous; travelers pay only for the flight they book with Mirai Flights.

**Does the assistant book the flight?** No. It finds and prices flights and gives a link; the traveler books on mirai.flights or in the Mirai app.

**How accurate are the prices?** Charter prices come from operators at the time of the search, and the fixed price is confirmed when the traveler books; while a search is still collecting, a cheaper offer for the same aircraft may arrive. An empty leg price depends on the number of passengers: with a group size, bookable legs are priced for that group, otherwise the list shows the minimum per jet. On-request legs show a guide price; the final one comes with the operators' offers.

**Where does it work?** Worldwide: any city or airport that `find_location` returns.

**Which languages and currencies?** `en`, `ru`, `de`, `es`, `it`, `fr`, and `EUR` or `USD`. Tools take `language` and `currency` per call; without `language` the server follows the client's `Accept-Language`, preferring English, and follow-ups of a charter search keep its language and currency. Links to an empty leg's page open mirai.flights in the traveler's language where the site has one.

## Connection details

| | |
|---|---|
| Endpoint | `https://mcp.mirai.flights/mcp` |
| Authentication | None. |
| Transport | Streamable HTTP, `POST` only, stateless. No `Mcp-Session-Id` is issued. `GET` returns `405`. |
| Protocol versions | `2026-07-28`, `2025-11-25`, `2025-06-18`, `2025-03-26`, `2024-11-05`. |
| Languages | `en`, `ru`, `de`, `es`, `it`, `fr`. |
| Currencies | `EUR` (default), `USD`. |
| Rate limits | Fair-use limits apply per client. Requests over the limit get HTTP `429`; charter searches over the limit return a tool error asking to retry in a minute. |
| Payments | None. No tool books or takes payment. |
| Privacy policy | https://mirai.flights/privacy |
| Terms of service | https://mirai.flights/terms |
| Support | info@mirai.flights |

## Repository contents

This repository holds the public listing and client packages for the hosted server; the server itself runs at the endpoint above.

- `server.json`: entry for the [official MCP Registry](https://registry.modelcontextprotocol.io).
- `glama.json`: maintainers for the [Glama](https://glama.ai/mcp/servers) listing.
- `.claude-plugin/marketplace.json` and `plugins/mirai-flights`: Claude Code plugin with the server and the `private-jet-search` skill.

## License

MIT, see [LICENSE](LICENSE).
