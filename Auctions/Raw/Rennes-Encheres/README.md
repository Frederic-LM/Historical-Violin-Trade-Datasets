# Rennes Enchères / Bretagne Enchères (Rennes)

The house's sales are listed under both names (Rennes Enchères, Bretagne Enchères; 32 place des Lices, Rennes). Until
22 November 2026 this folder was `Rennes` and held secondary files only.

## About the house
Rennes Enchères (Enchères Bretagne) is an auction house based at 32 place des Lices in Rennes, Brittany, offering valuations and sales of works of art, furniture and general estate property.
Source: [Drouot (auctioneer profile)](https://drouot.com/en/auctioneer/1341/rennes-encheres-bretagne), checked 2026-11-03.

## Files
House files, one per sale, `<sale day>_Rennes-Encheres.csv`: from the house's own results pages (bretagne-encheres.com,
'Résultats'), read 22 November 2026, and the house's lot descriptions, in French. Two sales: 23 June 2025 and
28 October 2026. Every lot of the violin family and its bows the house offered; a lot the results page shows without a
result is `unsold`. The house published no results for its sale of 8 December 2025: it is not here.

## Prices
`hammer` = the house's result as published ('Résultats sans frais': without the buyer's fees). The buyer's fees of the
28 October 2026 sale: 25 % of the hammer (the sale's terms as listed on interencheres.com); the house's conditions of
sale say 'frais acheteurs indiqués au catalogue'.

## Secondary files (`_snd`)
`<date>_Rennes-Encheres[_<sale number>]_snd.csv` (and `<date>_Rennes-Encheres_press.csv` for the press): lots of this house that the house's own
documents do not give (5 files, 40 lots).
They come from secondary sources, such as published compilations of auction results and the author's notes, and from
the press (`Press`). The columns are the same as in the house files; `description` is the maker's name as the source
writes it, and `type` the source's own category.

**`price_source`**
- `Cross-checked`: a second source gives the same price (or the same price without the buyer's premium).
- `Secondary`: one source only. Published when the source names the auction house and gives the day of the sale, or only
  its month (then `sale_date` is empty and the month is in the file name; the sale may have lasted two or three days).
- `Primary`: the price is confirmed by the house's own price list; the maker is still the secondary source's.
- `Press`: a press report of the sale, with `press_publication`, `press_date`, `press_page` and `press_link`.

`hammer` is the hammer price where the source gives it. Where only the month of a sale is known, `sale_date` is left empty
and the month is in the file name. A lot already in the house's own file is not repeated. One line per lot: where two
sources disagree, one price is kept and the other left out.
