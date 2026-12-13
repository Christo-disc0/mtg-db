# mtg-db

Text-only Magic: The Gathering card database for Commander deckbuilding with Claude. Data from [Scryfall](https://scryfall.com/docs/api/bulk-data) bulk files.

## Files
- `mtg_cards_<date>.gz` — every paper card legal in Commander, current Oracle text. One entry per card:
  `#Name` / cost · type · P/T / rules text (`~` = the card's own name, reminder text removed) / `CI` colour identity | `GAME CHANGER` | `P:` printings as SET(rarity C/U/R/M/S/B).
- `mtg_rulings_<date>.gz` — official rulings, grouped by card name.

Both are gzip text files: `zcat mtg_cards_*.gz | grep -A6 "^#Card Name"`.

## Updating (each new set)
1. Download **Default Cards** and **Rulings** from scryfall.com/docs/api/bulk-data.
2. Give them to Claude: "ενημέρωσε τη βάση".
3. Claude builds new dated files; upload them here and delete the old ones.
