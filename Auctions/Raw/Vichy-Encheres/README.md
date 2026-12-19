# Vichy-Enchères (Vichy)

Vichy-Enchères, "Instruments du quatuor" sales (all days: the trade and student lots of the first day included).
Three house sources, put together by lot number: the results documents (prices), the lot lists printed before the
sale (estimates) and the sale catalogues. The results documents include those the house published on interencheres.com
for each day of its sales (read 9 Nov 2026): they give the house's own result for the second and first days of many
sales whose lots were known before only from the lot lists, catalogues or secondary sources, and the March and
September sales. One line per lot: where a lot is in the lot list and in the catalogue of the same sale, the house's
result is in both lines.

## About the house
Vichy Enchères is a French auction house based in Vichy, founded in 1983 by Guy Laurent and now run by the auctioneer Étienne Laurent. Specialising in musical instruments from its founding, its own site says it is the world leader in the sale of bows.
Source: [Vichy Enchères (own site)](https://vichy-encheres.com/en/vichy-encheres-3/presentation/), checked 2026-11-03.

## Files
One file per sale: `<first day>_Vichy-Encheres[_<sale number>].csv`, the shared columns (see the Raw README), in this
order. The Bernard Millant collection sales (own lot numbers) are files of their own: `..._Millant.csv`.

## Columns at this house
| Column | Here |
|---|---|
| sale_number | the house's sale number, where its documents give it (from 2024) |
| sale_title | empty, except the Millant collection sales |
| sale_date | the day the lot was sold, where the document says it; empty otherwise |
| title | not given by the house (one text per lot): empty |
| description | the lot's text, in French, as printed (results document; else the lot list; else the catalogue) |
| estimate_low, estimate_high | from the lot list or the catalogue, where we hold one (one figure: estimate_high empty) |
| status | sold; unsold ("NV", no price, "non vendu"); "sold, price not published" ("sur demande"); empty: the lot is in the list or catalogue but not in a results document |
| hammer | the price where the document gives the hammer ("adjudication", "prix marteau") |
| price_with_fees | the price where the document gives it with the buyer's fees ("montant net", "TTC") |
| currency | FRF (French francs) for the sales up to December 2001, EUR from 2002 |

Each price is in one of the two columns, as the document prints it; a few sales print some days with fees and others
without (Dec 2020, Nov 2021).

## Fees
Buyer's fees, % of the hammer, incl. VAT, from the house's conditions of sale and absentee bid forms.

| Sales | Buyer's fees |
|---|---|
| Aug 1995 – Mar 2000 | 10.854 % (9 % + VAT 20.6 % on it; the house's catalogues) |
| Apr 2000 – Dec 2001 | 10.764 % (9 % + VAT 19.6 % on it) |
| euro sales up to Dec 2013 | 23.92 % (20 % + VAT 19.6 %) |
| Jan 2014 – May 2023 | 24 % (20 % + VAT 20 %) |
| Nov 2023 – Dec 2026 | 25 % |

Buyers bidding through Interenchères pay its own fee on top (1.5 % + VAT for advance bids; some prices with fees show
hammer x 1.276, i.e. 3 % + VAT). Seller's commission: 12 % + VAT, the house's terms since the reform of French
auctions (2002); before, the commissaires-priseurs' state tariff, 7 % + VAT (decree of 29 March 1985).

## Notes
Sales with no results document (list or catalogue only): no price, status empty.
1995-2002: the house's catalogues, from printed copies (typed), in French francs to 2001 (the estimates as printed,
in the short form of the time: "1.5/2.000" = 1 500 / 2 000 francs). Three sales also have the house's printed price
list (lot and hammer, in francs; the list does not name the currency): 30 November 1996 (lots 394-601 only, the
list's first page is missing), 5 December 1998 and 3 June 2000 (Saturday). A catalogue lot within the list's lot
numbers and not on it says `status` = unsold (not in the house's price list); a lot on the list and not in the typed
catalogue has no text. 31 May 1997: the hammers written by hand in the copy at the sale (a witness's note,
`price_source` Secondary). Until December 2026 these files said EUR, gave no price from the price lists and read
estimates such as "1.5/2.000" as 1 / 5; three files of this folder were other houses' catalogues and are now in
their own folders (15 May 1994: `Millon-Apollium/`, 27 March 2008: `Giafferi/`, 2 April 2012: `Artcurial/`).
1 December 2026: the house's sale page on interencheres.com, saved after the sale (233 lots sold, hammer; the 151
unsold lots are not in the file); no results are held for 2 and 3 December 2026.
Bernard Millant collections I (29 Nov 2017), II (5 Dec 2018) and III (27 Nov 2019): the house's results documents
(I: the author's copy; II and III: on interencheres.com, read 9 Nov 2026), `title` = their short line, `description` =
the catalogue's text. A catalogue lot missing from the results says `status` = unsold (not in the house's results).
Collection II: the house's results give 27 lots as unsold for which two secondary records agree on a price (a sale
after the auction, or another lot?): the house's result is kept. Before the house's results were read, collections II
and III carried the agreeing records' price (`price_source` = Cross-checked).
Millant estimates: the house's estimate sheets. Millant I: the sheet says "Jeudi 29 novembre 2017"; 29 Nov 2017
was a Wednesday, as in the catalogue.
June 2021, 1 and 2 June: the results document gives lot numbers and prices only (no text).
May-June 2022 (31 May - 2 June): the results file gives no day headings: sale_date empty.
Unsold lots with hammer 0 (12 lots, Nov 2010 - Dec 2018): the results document prints 0 in the price column for these
unsold lots; kept as printed.
Nov 2017: on 6 lots the price is printed at the end of the lot text; written in its column.

## Secondary files (`_snd`)
`<date>_Vichy-Encheres[_<sale number>]_snd.csv` (and `<date>_Vichy-Encheres_press.csv` for the press): lots of this house that the house's own
documents do not give (35 files, 515 lots). One file per sale: when we hold the house's own file of a sale, its secondary
information is in that file (a price on the house's lot, `price_source` Secondary or Cross-checked; a lot the house's
file lacks as a line with `text_source` Secondary) and there is no `_snd` file for that sale.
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
