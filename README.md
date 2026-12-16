# EatCue plugin for Grok

Find restaurants that trusted YouTube food creators actually visited on camera.
[EatCue](https://eatcue.app) maps every place selected food creators reviewed, merges
places that several creators agree on, and keeps the dishes they recommended, the
warnings they gave and the second in the video where they start eating.

## Installation

In Grok, open the plugin marketplace, search for **EatCue**, and install. No account,
API key or sign-in is needed.

## What you get

- **MCP server** `eatcue` at `https://eatcue.app/mcp` (Streamable HTTP, no auth,
  read-only).
- **Skill** `eatcue`: how to search by city or location, read consensus counts, present
  dishes and warnings, and flag disclosed sponsorships.

### Tools

| Tool | What it does |
|---|---|
| `list_cities` | Metro areas EatCue covers, with place, consensus and creator counts |
| `search_places` | Restaurants in a city or near a point, filtered by cuisine, price, consensus or sponsorship, sorted by consensus or distance |
| `get_place` | One restaurant: each creator's videos with a link that starts at the tasting moment, recommended dishes, warnings, sponsorship and a Google Maps link |
| `list_creators` | The food creators EatCue follows, optionally by city |
| `get_creator_places` | One creator's restaurants, optionally by city, cuisine, price or distance |

Every tool is marked `readOnlyHint` and none of them changes any data.

## Example prompts

- "Where do food YouTubers say I should get ramen in Tokyo?"
- "I'm at Taipei 101. What cheap places near me do several creators recommend?"
- "What should I order at the first one, and is there anything to avoid?"
- "Which food creators does EatCue follow in Osaka? Show me the first one's picks, without sponsored videos."
- "大阪有哪些多位博主都推荐的店？"

## Privacy, authentication and network

The plugin connects only to `https://eatcue.app/mcp`. There is no authentication and no
credential to configure. Requests carry only what the user searched for: a city, filters
and, for nearby searches, a point's coordinates. EatCue uses them to answer that request
and does not store or log them. See the [privacy policy](https://eatcue.app/en/privacy).

Links returned to the user point to `https://eatcue.app`, `https://www.youtube.com` and
`https://www.google.com/maps`.

## Support

Email hello@eatcue.app.

## License

MIT
