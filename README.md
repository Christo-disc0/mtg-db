# mtg-db

Magic: The Gathering card database for deckbuilding with Claude. The data files are unmodified [Scryfall bulk files](https://scryfall.com/docs/api/bulk-data).

## Files
- `mtg_cards_full_<date>.jsonl.gz`: Scryfall **Default Cards**, all fields. One JSON object per line, one line per printing: Oracle text, cost, type, colour identity, legality in every format, prices, set, collector number, language, `oracle_id` and `id` (the Scryfall ID).
- `mtg_rulings_full_<date>.jsonl.gz`: Scryfall **Rulings**. One JSON object per line: `oracle_id`, `source`, `published_at`, `comment`.

The two files join on `oracle_id`, which is the same for every printing of a card.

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
