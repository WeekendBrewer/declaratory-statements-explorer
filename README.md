# Declaratory Statements Explorer

Static GitHub copy of Alex Dobrev’s [Netlify explorer](https://dec-statements-explorer.netlify.app/). It retains search, theme/year filters, charts, case details, and browser-only CSV import. This copy does not include the original site’s analytics tag. The GitHub copy and the Netlify deployment are independent.

## Run and update

Serve the repository root over HTTP (for example, `python -m http.server 8000`) and open `http://localhost:8000/`. The page reads `declaratory-statements.csv` in the same folder. An imported CSV is for the current browser session only. To update the default dataset, append verified rows to the file and keep its eight columns and column names.

## December 19, 2026 data review

All 346 original rows were preserved. The newest historical records on the Netlify site were from 2024, including the Seaport Master Association order signed July 12 and filed July 16, 2024. Seven later substantive dispositions from the Florida Division of Condominiums, Timeshares, and Mobile Homes were verified against Section VII of the Florida Administrative Register, bringing the GitHub dataset to 353. The last matching published disposition found was November 24, 2026; the Register was checked through December 18, 2026. The change does not add petitions, withdrawals, or decisions that only decline to reach the merits. A disposition that addresses the merits in part is included with that limitation (Skyline).

The seven new entries link to the signed orders in Florida’s [Agency Indexed Orders database](https://www.doah.state.fl.us/FLAIO/). Their `date` values are the agency clerk’s filing dates stamped on the orders, not the dates the notices were published. The Skyline order is posted without its supporting documents. The dataset is a research aid, not a comprehensive agency record or a statement of current law.

| Case | Order PDF | Florida Administrative Register disposition notice |
| --- | --- | --- |
| Ocean Pearl / Jane Rosenbaum | [Signed order](https://www.doah.state.fl.us/FLAID/DPR/2026/DPR_0_03052026_075911910.pdf) | [March 9, 2026, no. 30609046](https://flrules.org/Faw/FAWDocuments/FAWVOLUMEFOLDERS2026/5246/5246doc.pdf#page=24) |
| Antigua II / Marcella Stock | [Signed order](https://www.doah.state.fl.us/FLAID/DPR/2026/DPR_0_08052026_024330009.pdf) | [August 6, 2026, no. 31212386](https://flrules.org/Faw/FAWDocuments/FAWVOLUMEFOLDERS2026/52152/52152doc.pdf#page=23) |
| La Bonne Vie / Bob Habib | [Signed order](https://www.doah.state.fl.us/FLAID/DPR/2026/DPR_0_09142026_092356826.pdf) | [September 11, 2026, no. 31358953](https://flrules.org/Faw/FAWDocuments/FAWVOLUMEFOLDERS2026/52177/52177doc.pdf#page=10) |
| Skyline Orlando / Skyline Fractional | [Signed order](https://www.doah.state.fl.us/FLAID/DPR/2026/DPR_0_09142026_092503457.pdf) | [September 11, 2026, no. 31359535](https://flrules.org/Faw/FAWDocuments/FAWVOLUMEFOLDERS2026/52177/52177doc.pdf#page=10) |
| NHC-FL144 / Siri Properties | [Signed order](https://www.doah.state.fl.us/FLAID/DPR/2026/DPR_0_09292026_083535233.pdf) | [September 28, 2026, no. 31415213](https://flrules.org/Faw/FAWDocuments/FAWVOLUMEFOLDERS2026/52188/52188doc.pdf#page=12) |
| Wildewood Springs II-B / J.W. Hanseman | [Signed order](https://www.doah.state.fl.us/FLAID/DPR/2026/DPR_0_11032026_021941582.pdf) | [October 26, 2026, no. 31540537](https://flrules.org/Faw/FAWDocuments/FAWVOLUMEFOLDERS2026/52208/52208doc.pdf#page=13) |
| Altamonte Ridge | [Signed order](https://www.doah.state.fl.us/FLAID/DPR/2026/DPR_0_12032026_105802800.pdf) | [November 24, 2026, no. 31654124](https://flrules.org/Faw/FAWDocuments/FAWVOLUMEFOLDERS2026/52228/52228doc.pdf#page=26) |
