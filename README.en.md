# qazaq-law-docx

**A Claude skill that formats legal documents in Word according to the rules of the Republic of Kazakhstan.**

[Русский](README.md) · [Қазақша](README.kk.md)

A contract in Kazakh, Russian and English in three parallel columns. An order where each language version sits on its own sheet. Numbering that does not fall apart when the text is edited. Claude does all of this on its own: just ask it to draft the document.

![Trilingual contract](docs/images/contract-kk-ru-en-1.png)

## What the skill does

**Contract documents** (agreements, amendments, public offers, regulations):
- one, two or three languages in parallel columns of an invisible table;
- multi-level automatic numbering `1.` / `1.1.` / `1.1.1.` in a separate narrow column, with no numbers in the language columns;
- 12 pt font, margins 3 / 1 / 2 / 2 cm, page numbers as "1/x".

**Internal corporate documents** (orders, resolutions, certificates, letters, acts, applications, powers of attorney) under the Rules on Documentation approved by Order No. 236 of the Minister of Culture and Sports of Kazakhstan dated 25 August 2023:
- 14 pt font, items `1.` and sub-items `1)`, page number at the top centre from the second page;
- each language version starts on a new page, with one number and date and continuous page numbering (para. 15 of the Rules);
- order structure: heading, preamble, ORDER (ПРИКАЗЫВАЮ / БҰЙЫРАМЫН), responsible person and deadline for each action, supervision clause last;
- dates in words, signature block without "for" signatures or facsimiles, approval stamp, "prepared by" note, certified copy.

**Before starting**, the skill asks which font to use (Times New Roman or Arial, para. 31 of the Rules) and whether the document will be printed double-sided. For double-sided printing it turns on mirror margins so that the wide margin on the back is at the binding edge (para. 7 of the Rules).

The [mapping table](docs/pravila-mapping.md) links each rule of the skill to the relevant paragraph of the Rules (in Russian). Requirements that apply only to government bodies are left out.

## Examples

All examples were built with this skill for fictional companies.

| File | Shows |
|---|---|
| [contract-kk-ru-en.docx](examples/contract-kk-ru-en.docx) ([PDF](examples/contract-kk-ru-en.pdf)) | Trilingual contract in columns |
| [contract-ru.docx](examples/contract-ru.docx) ([PDF](examples/contract-ru.pdf)) | The same contract in one language |
| [order-kk-ru.docx](examples/order-kk-ru.docx) ([PDF](examples/order-kk-ru.pdf)) | Order with Kazakh and Russian versions on separate sheets |

Screenshots were rendered in LibreOffice. In Word with automatic hyphenation the contract columns look tighter.

## Installation

**Claude (web, desktop, mobile):**
1. Download [dist/qazaq-law-docx.zip](dist/qazaq-law-docx.zip).
2. Make sure Code execution and file creation is enabled in Settings > Capabilities.
3. Open Customize > Skills, click "+", then "Create skill" and "Upload a skill".
4. Upload the ZIP file. The skill appears in your list and can be toggled on or off.

**Claude Code:** copy the `skills/qazaq-law-docx` folder to `~/.claude/skills/`. Skills uploaded to Claude also load in Claude Code when you sign in with the same account.

More: [Use skills in Claude](https://support.claude.com/en/articles/12512180).

## Usage

The skill turns on by itself when you ask Claude to draft or format a document, for example:

- "Draft a services agreement in Kazakh, Russian and English between … LLP and … LLP"
- "Prepare a bilingual hiring order"
- "Format an employment certificate for …"

The skill handles formatting. The content, terms and legal references must be checked by a lawyer: the skill does not replace legal review.

## Author

**Dinmuhammed Baltabay**, lawyer with 12+ years of practice in Kazakhstan, corporate law, fintech and digital assets.

[LinkedIn](https://www.linkedin.com/in/dinmuhammed/)

Questions and ideas: [Discussions](https://github.com/dinseito/qazaq-law-docx/discussions). Bugs: [Issues](https://github.com/dinseito/qazaq-law-docx/issues).

## License

[CC BY 4.0](LICENSE). You may use, share and adapt the skill, including commercially, provided you credit the author (Dinmuhammed Baltabay) with a link to this repository and indicate any changes.
