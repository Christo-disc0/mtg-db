# mtg-db

Magic: The Gathering card database for deckbuilding with Claude. The data files are unmodified [Scryfall bulk files](https://scryfall.com/docs/api/bulk-data).

## Files
- `mtg_cards_full_<date>.jsonl.gz`: Scryfall **Default Cards**, all fields. One JSON object per line, one line per printing: Oracle text, cost, type, colour identity, legality in every format, prices, set, collector number, language, `oracle_id` and `id` (the Scryfall ID).
- `mtg_rulings_full_<date>.jsonl.gz`: Scryfall **Rulings**. One JSON object per line: `oracle_id`, `source`, `published_at`, `comment`.

The two files join on `oracle_id`, which is the same for every printing of a card.

## Decks
`decks/fiendish-nature-pool.csv` is a pilot: the card pool of one Commander deck as a plain table, one row per card, ready for SQL. It joins to the card file on the card name.

| Column | Meaning |
|---|---|
| `deck` | Deck the row belongs to |
| `card` | Card name, with both faces for double-faced cards |
| `copies_in_deck` | Copies in the current 100; 0 for candidates |
| `tier` | 0 = the reason the deck exists, 1 = the rest of the 100, 2 = strongest candidates, 3 = deep pool |
| `tier_source` | `confirmed` = decided by me, `proposed` = suggested by Claude and not reviewed yet |
| `cluster` | Group of cards that do a similar job |
| `tags` | Short labels, e.g. `GC` = Game Changer |
| `role` | What the card does in this deck |

Tiers 0 and 1 together are the deck, so their copies always add up to 100.

## Example
```python
import gzip, json

with gzip.open("mtg_cards_full_2026-12-13.jsonl.gz", "rt", encoding="utf-8") as f:
    for line in f:
        line = line.strip().rstrip(",")
        if not line.startswith("{"):
            continue
        card = json.loads(line)
        if card["name"] == "Seven Dwarves":
            print(card["set"], card["collector_number"], card["prices"]["eur"])
```

## Updating
1. Download **Default Cards** and **Rulings** from the Scryfall bulk data page.
2. Give them to Claude: "ενημέρωσε τη βάση".
3. The new files replace the old ones. Older versions, with their prices, stay in the Git history.

Prices are a snapshot from the date in the file name.
