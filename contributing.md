# Contributing

Contributions are welcome. This list is a curated collection of the best Stream Deck resources, not an exhaustive dump of every related repository.

Put each item in the stack it actually uses:

1. **USB HID** — Opens the device over USB HID (or Network Dock TCP). Replaces the official Stream Deck app.
2. **Stream Deck app plugins** — Launched by the official app; talks WebSocket. Never opens HID.

A host that opens HID and *also* loads official plugins (OpenDeck, integratedeck) belongs under USB HID applications.

Bitfocus Companion, Satellite, Buttons, Listener, and the Companion Marketplace plugin belong under Companion related, even when one of them is technically a Stream Deck app plugin.

## Adding an item

1. Open a pull request that adds the entry to the appropriate section of `README.md`.
2. Keep the format `- [Name](url) - Description.`
3. Start the description with an uppercase letter and end it with a period.
4. Put new items at the bottom of the relevant section, unless there is a clear reason to group them with an existing entry.
5. Prefer projects that are maintained, documented, and useful to other developers.

Do **not** add:

- Unmaintained, archived, or undocumented projects (use `archived.md` if one is introduced later)
- Duplicate entries
- Marketing blurbs, affiliate links, or closed-source products with no public technical value
- Official Elgato plugin marketplace listings unless they are notable developer resources

## Repository metadata

If you maintain this GitHub repository, set topics to at least `awesome`, `awesome-list`, and `streamdeck`. Keep the default branch named `main`.
