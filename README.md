# Libya law: case law

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Libya's case law, which global-law reads at `libya/national/caselaw/`.

Decisions of the Supreme Court of Libya (المحكمة العليا), in Arabic, one file and one commit per decision, in decision-date order, dated the day the Court decided. Layout: `المحكمة-العليا/<السنة>/<الدائرة>-<رقم الطعن>-<السنة القضائية>ق.md`, each with YAML front matter (court, chamber, date, number, judicial_year, url, source, text).

Sources:
- the Supreme Court's own site, supremecourt.gov.ly: its "طعون مختارة" (selected appeals) listings with the Court's principle headline for each decision, the judgment PDFs, and its published collections of principles (المبادئ الدستورية، المدنية، الجنائية؛ القضاء الإداري والدستوري). The site's server has not answered since November 2026 (502 behind its firewall), so these are read from the Internet Archive's copies of the Court's pages and files; each record's `url` is the copy used;
- the DCAF database of Libyan security-sector legislation (security-legislation.ly), for constitutional rulings it transcribes (unofficial transcription).

`text: full` records carry the judgment as its PDF's text layer gives it, or, for 93 judgments whose PDF draws its text as outlines or scrambles its digits, as OCR reads the PDF: each says so in its front matter (`text_source`) and its commit (`Text-source: text by OCR ...`), and its OCR text is checked (the decision's number, an Arabic vocabulary test of the Court's own texts, a decision date that fits) before it is used; `text: principle` records carry the principle(s) the Court published for that decision (its headline in the listings, or the principle and citation in its collections), because the judgment PDF draws its text as outlines (no text layer) or its font scrambles the digits of dates and numbers; these PDFs are being read by OCR, and each becomes `text: full` once its OCR text passes its checks. Decisions on personal status, family, minors and sexual offences are not published here.

Currently: 149 decisions from 1964-05-16 to 2026-01-28 (101 with full text, 48 with the Court's principles only). Universe: 2,000 (the Law Society of Libya's own count of Supreme Court rulings online, '2,000+' (lawsociety.ly/llms.txt, read 2026-12-08), the largest online collection of them; it is not used as a source because its terms require written permission for its digitised texts).
