# Giafferi (Paris)

## Files
`2008-03-27_Giafferi.csv`: the house's catalogue of its sale "Instruments de Musique" of Thursday 27 March 2008, from
a printed copy (typed): every lot of the violin family, the house's text and estimate, in French. No results: the
house's prices of that sale are not known (`status` and prices empty). Until December 2026 this file was published by
mistake in the Vichy folder.


## About the house
Giafferi is the Paris auction office of commissaire-priseur Dominique Giafferi, based on rue Saint-Lazare in the 8th arrondissement; he was a prominent wine and generalist auctioneer at Drouot-Montaigne. Founding year not confirmed.
Source: [Annuaire des commissaires-priseurs](https://www.annuaire-commissaire-priseur.fr/commissaire-priseur/giafferi/), checked 2026-11-03.

## Secondary files (`_snd`)
`<date>_Giafferi[_<sale number>]_snd.csv` (and `<date>_Giafferi_press.csv` for the press): lots of this house that the house's own
documents do not give (1 file, 60 lots).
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
