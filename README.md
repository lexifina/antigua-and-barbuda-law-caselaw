# Antigua and Barbuda: case law in git

Judgments of the Eastern Caribbean Supreme Court in and for Antigua and Barbuda (the High Court of Justice and the Eastern Caribbean Court of Appeal), and of the Privy Council and the Caribbean Court of Justice where the court site lists them for Antigua and Barbuda, as the Eastern Caribbean Supreme Court publishes them on [judgments.eccourts.org](https://judgments.eccourts.org/category/antigua-barbuda/): one file and one commit per decision, dated noon America/Antigua on the day of judgment the court records.

**What is in it now:** 1138 decisions (864 High Court, 266 Court of Appeal, 6 Privy Council, 1 Caribbean Court of Justice, 1 Industrial Court), 1991 to 2026, under `caribbean-court-of-justice/`, `court-of-appeal/`, `high-court/`, `industrial-court/`, `privy-council/`, by year. The site lists 1,360 Antigua and Barbuda entries; the rest are listed below.

The text is the court site's own text of each judgment, as its WordPress API serves it (some come from the text layer of the linked PDF); 12 judgments whose PDF is page scans with no text layer are read by OCR (Tesseract, locally) and say so in their header and commit (`Text-source: text by OCR ...`); their text is checked against the vocabulary of the court's typed judgments and the year of judgment, and goes through the same protection, but is not proof-read; otherwise nothing is checked against the PDF. Each commit carries `Court:`, `Decided:`, `In-force:`, `Text-source:`, `Source:` and `Source-pdf:` trailers, and `Case-number:` where the site records one.

## Left out

183 protected matters are not taken: children, adoption, family and matrimonial disputes (including parties who share a surname), sexual offences and anonymised parties, judged from the title and the first page. They are not listed here.

- Regina v Elton Charles (https://judgments.eccourts.org/regina-v-elton-charles/): no day of judgment recorded
- David Carty v Hubery Hughes (https://judgments.eccourts.org/david-carty-v-hubery-hughes/): no day of judgment recorded
- Trevor Nathaniel v Donel Forde (https://judgments.eccourts.org/trevor-nathaniel-v-donel-forde/): not a judgment category (digest or other)
- Abel Okalla v Rosogenie Jones (https://judgments.eccourts.org/abel-okalla-v-rosogenie-jones/): the site serves no text and its PDF link does not resolve
- March 12 – 16, 2007 (https://judgments.eccourts.org/march-12-16-2007/): not a judgment category (digest or other)
- July 7th – 8th, 2008 (https://judgments.eccourts.org/july-7-8-2008/): not a judgment category (digest or other)
- July 20th – 23rd 2009 (https://judgments.eccourts.org/july-20-23-2009/): not a judgment category (digest or other)
- Stuart Lockhart v Caribbean Developments (Antigua) Ltd et al (https://judgments.eccourts.org/stuart-lockhart-v-caribbean-developments-antigua-ltd-et-al/): the PDF is page scans with no text layer (not OCRed)
- Jessica Hood v Free Trade and Processing Zone Commission et al (https://judgments.eccourts.org/jessica-hood-v-free-trade-and-processing-zone-commission-et-al/): the site serves no text and its PDF link does not resolve
- Mark Smith et al v The Attorney General of Antigua and Barbuda (https://judgments.eccourts.org/mark-smith-et-al-v-the-attorney-general-of-antigua-and-barbuda/): the PDF is page scans with no text layer (not OCRed)
- Goddard Catering Group (Antigua) Ltd et al v Steve Brown (https://judgments.eccourts.org/goddard-catering-group-antigua-ltd-et-al-v-steve-brown/): the PDF is page scans with no text layer (not OCRed)
- Geo w Bennett, Bryson & Co Ltd et al v Akindele Looby (https://judgments.eccourts.org/geo-w-bennett-bryson-co-ltd-et-al-v-akindele-looby/): the site serves no text and its PDF link does not resolve
- The Public Utilities Authority v Lester Bryant Bird et al (https://judgments.eccourts.org/the-public-utilities-authority-v-lester-bryant-bird-et-al/): the site serves no text and its PDF link does not resolve
- The Supervisory Authority v The Liquidators of Eurofed Bank (https://judgments.eccourts.org/the-supervisory-authority-v-the-liquidators-of-eurofed-bank/): the site serves no text and its PDF link does not resolve
- Gladston Joseph v First Caribbean International Bank (https://judgments.eccourts.org/gladston-joseph-v-first-caribbean-international-bank/): the PDF is page scans with no text layer (not OCRed)
- Kings Casino Ltd v Grand Royal Antiguan Beach Resorts Ltd (https://judgments.eccourts.org/kings-casino-ltd-v-grand-royal-antiguan-beach-resorts-ltd/): the PDF is page scans with no text layer (not OCRed)
- Antigua Aggregates Ltd v Attorney General et al (https://judgments.eccourts.org/antigua-aggregates-ltd-v-attorney-general-et-al/): the site serves no text and its PDF link does not resolve
- George Lewis v Gretina Lindsay (https://judgments.eccourts.org/george-lewis-v-gretina-lindsay/): the site serves no text and its PDF link does not resolve
- Luis Jarvis et al v American Airlines Inc. (https://judgments.eccourts.org/luis-jarvis-et-al-v-american-airlines-inc/): no day of judgment recorded
- Liat (1974) Limited v George Knowles (https://judgments.eccourts.org/liat-1974-limited-v-george-knowles/): the PDF is page scans with no text layer (not OCRed)
- Patrick Rupert Henry et al v The Queen (https://judgments.eccourts.org/patrick-rupert-henry-et-al-v-the-queen/): the PDF is page scans with no text layer (not OCRed)
- Jolly Beach Hotel v Samuel Simon et al (https://judgments.eccourts.org/jolly-beach-hotel-v-samuel-simon-et-al/): the PDF is page scans with no text layer (not OCRed)
- Sentinel Insurance Co. Ltd. v Nathaniel Bradshaw (https://judgments.eccourts.org/sentinel-insurance-co-ltd-v-nathaniel-bradshaw/): the PDF is page scans with no text layer (not OCRed)
- John Martin et al v Bernice Lake et al (https://judgments.eccourts.org/john-martin-et-al-v-bernice-lake-et-al/): the PDF is page scans with no text layer (not OCRed)
- Everette Byers v The Queen (https://judgments.eccourts.org/everette-byers-v-the-queen/): the PDF is page scans with no text layer (not OCRed)
- Phoebe Boatswain v George Pigott (https://judgments.eccourts.org/phoebe-boatswain-v-george-pigott/): the PDF is page scans with no text layer (not OCRed)
- St. Clair Simon v The Queen (https://judgments.eccourts.org/st-clair-simon-v-the-queen-2/): the PDF is page scans with no text layer (not OCRed)
- William I. Martin et al v Cuthwyn Lake et al (https://judgments.eccourts.org/william-i-martin-et-al-v-cuthwyn-lake-et-al/): the PDF is page scans with no text layer (not OCRed)
- William I.Martin et al v Cuthwyn Lake et al (https://judgments.eccourts.org/william-i-martin-et-al-v-cuthwyn-lake-et-al-2/): the PDF is page scans with no text layer (not OCRed)
- Hubert Henry v Donald Halstead (https://judgments.eccourts.org/hubert-henry-v-donald-halstead-2/): the PDF is page scans with no text layer (not OCRed)
- Liat (1974) Limited v Leonard Tomplinson (https://judgments.eccourts.org/liat-1974-limited-v-leonard-tomplinson/): the PDF is page scans with no text layer (not OCRed)
- Janet Boustany v George Pigott (https://judgments.eccourts.org/janet-boustany-v-george-pigott/): the PDF is page scans with no text layer (not OCRed)
- Hubert Henry v Donald Halstead (https://judgments.eccourts.org/hubert-henry-v-donald-halstead/): the PDF is page scans with no text layer (not OCRed)
- LIAT (1974) Ltd v Roger Greenidge (https://judgments.eccourts.org/liat-1974-ltd-v-roger-greenidge/): the PDF is page scans with no text layer (not OCRed)
- The Antigua Hotels & Tourists Association v Sundry Workers (https://judgments.eccourts.org/the-antigua-hotels-tourists-association-v-sundry-workers/): the PDF is page scans with no text layer (not OCRed)
- The Antigua Hotels & Tourist Association v Sundry Workers (https://judgments.eccourts.org/the-antigua-hotels-tourist-association-v-sundry-workers/): the PDF is page scans with no text layer (not OCRed)
- James N. Thompson v Paul A. Corroon Liep Corroon (https://judgments.eccourts.org/james-n-thompson-v-paul-a-corroon-liep-corroon/): the PDF is page scans with no text layer (not OCRed)
- Liat (1974) Limited v Leeward Islands Aeronautical Engineers Association (https://judgments.eccourts.org/liat-1974-limited-v-leeward-islands-aeronautical-engineers-association/): the PDF is page scans with no text layer (not OCRed)
- Ruth Browne v Clair Perry (https://judgments.eccourts.org/ruth-browne-v-clair-perry/): the PDF is page scans with no text layer (not OCRed)

## Sources

| Source | Kind | Notes |
| --- | --- | --- |
| [Eastern Caribbean Supreme Court, judgments](https://judgments.eccourts.org/category/antigua-barbuda/) | Judgments (text as served, PDFs) | Read on 26 November 2026 through `/wp-json/wp/v2/posts?categories=34`; robots.txt allows all; no terms of use for the judgments were found |

Built by `tools/caselaw_build.py` from the saved API response. Not legal advice and not an official publication. Licence: see `LICENSE`.
