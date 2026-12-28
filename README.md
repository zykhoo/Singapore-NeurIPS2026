# Where to find conference information

A practical guide to scraping information about papers accepted at computer science and AI conferences.

## 1. Choosing where to scrape from

The choice of source depends on two factors: how urgently the information is needed and how accurate and complete it needs to be.

| Urgency ↑ / Accuracy → | Low accuracy required | High accuracy required |
| :--- | :--- | :--- |
| **High urgency** | **OpenReview** — use the API. | **PANIK**<br><img src="https://i.pinimg.com/originals/1f/4b/ec/1f4bec34799c8a37a2d2ebfdd220a2c5.jpg?nii=t" alt="Panik meme" width="150"><br>Then combine OpenReview and the conference website. |
| **Low urgency** | **Paper Copilot** — read the JSON file. | **Conference website** — scrape the official paper listings. |


Here, accuracy refers not just to whether individual records are correct, but also to whether the list of accepted papers is complete and their presentation details are up to date.

## 2. Sources of information

### Paper Copilot — low urgency, low accuracy required

[Paper Copilot](https://papercopilot.com/) aggregates information about papers from major AI and computer science conferences.

- Conference paper data is available in JSON files, so the scraper generally just needs to locate and read the relevant JSON file.
- It is convenient for gathering information across conferences and years without writing a separate scraper for each conference.
- However, Paper Copilot sometimes misses papers. Do not assume that its paper list is exhaustive.

### OpenReview — high urgency, low accuracy required

[OpenReview](https://openreview.net/) provides an API that can be used to obtain information about papers and their authors programmatically.

- Use the [OpenReview API](https://docs.openreview.net/) to retrieve papers for the relevant conference, year and track.
- Where the data is publicly available, the API makes it possible to gather large amounts of information quickly.
- Check the acceptance status of submissions where available; not every submission on OpenReview is an accepted paper.
- The information may not be as complete or up to date as the official conference website, particularly for sessions and presentation types (oral, spotlight or poster).
- This approach works best when the conference is approaching and the relevant OpenReview records are already publicly available.

### Conference website — low urgency, high accuracy required

The official website of the respective conference is generally the preferred source for the final list of accepted papers and presentation details.

- Find the conference's accepted-papers page, virtual conference programme or schedule.
- Conference websites often require conference-specific scrapers because their structures differ.
- For websites that expose the information directly in HTML, Python's `BeautifulSoup` is typically sufficient. If the page loads its data dynamically, check whether there is an underlying JSON endpoint before resorting to browser automation.
- Conference websites are often updated in the final one or two weeks before the conference. Once the official programme is available, scrape directly from it.
- Cross-check the paper count against any officially published acceptance statistics, where available.

### PANIC — high urgency, high accuracy required

First, [panic](https://www.pinterest.com/pin/302093087509773541/).

Then combine the conference website with OpenReview:

1. Retrieve the available papers and metadata from OpenReview using its API.
2. Scrape the latest paper listings and programme from the conference website.
3. Match papers using their OpenReview links or forum IDs where possible; otherwise, use titles and author names.
4. Use the conference website as the primary source for accepted-paper lists, sessions and presentation types. Use OpenReview to enrich records with additional paper and author information.
5. Identify missing papers, unmatched records and discrepancies between the sources. Where the programme is not yet final, mark fields as pending rather than guessing.
6. Re-scrape the official conference website when its final programme is released or updated (often approximately one or two weeks before the conference).

High urgency does not necessarily mean that the final information is already available. Combining both sources should help maximise coverage, but some information may still need to be verified later.

## 3. Which papers should be scraped?

For major AI conferences, the tracks of interest are typically:

| Track | What to collect |
| --- | --- |
| Main track | Accepted research papers |
| Datasets and Benchmarks track | Accepted papers on datasets, benchmarks and evaluation |
| Position Papers track | Accepted position papers |

Track names and availability vary by conference and year. The above refers to the main conference programme; workshop papers, tutorials and other associated events are generally outside the scope unless specifically required.

## 4. What information should be scraped?

### Paper-level information

| Field | Preferred source | Notes |
| --- | --- | --- |
| Conference and year | Conference website | Useful when combining data across conferences. |
| Track | Conference website | Main, Datasets and Benchmarks, Position Papers, etc. |
| Paper title | Conference website / OpenReview | Retain the original title. |
| Authors | Conference website / OpenReview | Retain the original author order. |
| Session | Conference website | Session name, identifier or listing, where available. |
| Presentation type | Conference website | Oral, spotlight, poster or other designation, where applicable. |
| OpenReview link | Conference website | The link provides access to additional paper and author information. |
| OpenReview forum ID | OpenReview | Useful for matching and deduplicating records. |
| Conference paper URL | Conference website | Useful for reference and verification. |

### Author-level information

Starting from the OpenReview link associated with each paper:

1. Retrieve the authors and their associated OpenReview profile IDs, where available.
2. Follow the author IDs to the corresponding OpenReview profiles.
3. Retrieve their institutional affiliations from the profiles, where available.

| Field | Notes |
| --- | --- |
| Author name | Name as listed on the paper. |
| Author order | Position in the author list. |
| OpenReview profile ID | Stable identifier for matching authors across papers. |
| OpenReview profile URL | Link to the author's profile. |
| Institution(s) | Record the affiliation(s) where available. |

An author's current OpenReview profile affiliation may differ from their affiliation at the time of publication. Where historical affiliations are required, check the paper itself or the applicable dated history in the author's profile. Some authors may not have publicly accessible profiles or complete affiliation information.

## 5. Recommended scraping workflow

```
Conference website
    └── Accepted-papers list / programme
          ├── Title, authors, track
          ├── Session and presentation type
          └── OpenReview link
                └── OpenReview paper record
                      └── Author names and profile IDs
                            └── OpenReview author profiles
                                  └── Institutions
```

If urgency is high, start with OpenReview instead and supplement the records with the official conference programme as soon as it becomes available.

For downstream use, it is useful to maintain two linked datasets:

- **Papers:** one row per accepted paper, containing its metadata, presentation details and source links.
- **Paper–author records:** one row per author per paper, containing the author's order, OpenReview profile ID and institutional affiliation.

Keep source URLs and the date on which the data was retrieved so that the dataset can be checked and updated later.


# Singapore at NeurIPS 2026 — Technical documentation

**Website:** [Singapore at NeurIPS 2026](https://zykhoo.github.io/Singapore-NeurIPS2026/)  
**Repository:** [zykhoo/Singapore-NeurIPS2026](https://github.com/zykhoo/Singapore-NeurIPS2026)  
**Documentation reviewed:** 22 December 2026  
**Published website's stated collection date:** 27 November 2026

## 1. Purpose and scope

The project identifies accepted NeurIPS 2026 papers with at least one author affiliated with one of five selected Singapore research institutions and presents them in a searchable public directory. It covers the Main, Evaluations & Datasets, and Position Paper tracks for Sydney, Atlanta and Paris. Journal Track, the ML Reproducibility Challenge (MLRC), Bridging the Future and other tracks are outside its scope.

The project separates data acquisition from affiliation filtering and publication. This allows the institution list to be revised without scraping the entire conference again.

The published website displays 562 distinct papers: 6 oral, 22 spotlight and 534 poster papers. A paper is counted once in the overall total even if several authors or institutions match. Institution counts overlap.

| Institution | Papers on live website |
|---|---:|
| National University of Singapore (NUS) | 273 |
| Nanyang Technological University (NTU) | 260 |
| A*STAR | 40 |
| Singapore Management University (SMU) | 38 |
| Singapore University of Technology and Design (SUTD) | 28 |
| Unique papers across all five | 562 |

These are counts from the published site observed on 22 December, not the sum of independent institution counts or a census of all Singapore organizations.

## 2. Pipeline at a glance

```mermaid
flowchart TD
    A[NeurIPS schedule JSON, export, listings and paper pages] --> B[neurips2026_papers_authors.ipynb]
    C[OpenReview accepted notes and author profiles] --> B
    B --> D[papers.csv]
    B --> E[authors.csv]
    D --> F[filter_by_affiliation.ipynb]
    E --> F
    G[affiliations.csv] --> F
    F --> H[matched_papers.csv]
    F --> I[matched_authors.csv]
    H --> J[index.html]
    I --> J
    J --> K[GitHub Pages]
```

The first notebook builds the conference-wide dataset; the second notebook selects papers using a configurable institution dictionary; the website loads the resulting CSV files and filters them in the visitor's browser. It does not scrape NeurIPS or OpenReview at page-load time.

## 3. Data acquisition

Notebook: [neurips2026_papers_authors.ipynb](https://github.com/zykhoo/Singapore-NeurIPS2026/blob/main/neurips2026_papers_authors.ipynb), sections 1.1–2.6.

### 3.1 NeurIPS conference metadata

Multiple official NeurIPS sources are combined because coverage can vary across endpoints and over time.

| Source | Information collected |
|---|---|
| [Virtual schedule JSON](https://neurips.cc/static/virtual/data/neurips-2026-orals-posters.json) | Event and paper identifiers, titles, decisions, sessions, rooms, times, board numbers, links, author information and source/track hints. |
| [Conference Download Data page](https://neurips.cc/Downloads/2026) | Conference paper list, titles, virtual-site URLs and the authors/affiliations registered for the conference. A requests session obtains the form's CSRF token and submits the CSV export request. |
| City-specific oral and spotlight listings | Identifies oral and spotlight papers, including following links to oral session pages; reconciles oral event identifiers with paper identifiers and titles. |
| City-specific track listings | Identifies Evaluations & Datasets, Position, Journal and Bridging the Future papers. |
| Individual paper pages | Fills missing location, poster session, board, times and OpenReview links. |

The notebook uses Python `requests`, Beautiful Soup, pandas and regular expressions rather than a browser-driven web scraper.

### 3.2 Cleaning, matching and classification

1. Read the schedule JSON and remove exact duplicate event records. Separate oral events from paper records.
2. Extract the NeurIPS virtual-site identifier from the paper URL and normalize titles for cross-source matching (HTML decoding, whitespace cleaning, accent folding, case and punctuation normalization).
3. Form the master paper list from the CSV export and add paper IDs present only in the schedule JSON. Deduplicate export rows using virtual-site ID and normalized title; distinguish different papers sharing a page.
4. Assign tracks using shared-page detection for MLRC, schedule source hints, and track-specific listing pages, in that order. If other tracks have been successfully checked, remaining papers can be treated as Main; otherwise an unknown label is retained temporarily. Exclude known out-of-scope tracks and log them.
5. Resolve presentation type from schedule decisions, related oral events, normalized-title matches and oral/spotlight listings. The precedence is oral > spotlight > poster. The default poster classification requires successful listing coverage; otherwise unknown status is possible.
6. Obtain location from session/room information and identify poster board and session time. Fetch individual pages for incomplete cases. A redirect-derived city is marked unverified when stronger evidence is unavailable.
7. Convert schedule times to the venue's local timezone: Australia/Sydney, America/New_York or Europe/Paris.

The scraper retains provenance in fields such as `track_source`, `status_source` and `location_source`.

### 3.3 Request management

The default NeurIPS request delay is 0.5 seconds across threads (approximately two requests per second), and the notebook uses up to three workers for paper-page retrieval. Successful HTTP responses are cached in `neurips2026_output/cache/http/`. Transient errors and rate limits are retried with backoff or the server's Retry-After value when available.

`USE_CACHE=True` reuses HTTP responses; cached OpenReview notes and profiles are loaded separately. For a fresh snapshot, archive/remove the relevant cache files rather than assuming one flag invalidates every cache. `LIMIT=50` allows a quick trial; restore `LIMIT=None` for production data. Set an appropriate contact address in the scraper's User-Agent. Runtime depends on missing metadata, source availability, API rate limits and cached data.

## 4. OpenReview reconciliation and author affiliation enrichment

### 4.1 Accepted-paper notes

The notebook logs into the [OpenReview API v2](https://api2.openreview.net) using `openreview-py`. The three accepted venue IDs used in bulk note queries are:

- `NeurIPS.cc/2026/Conference`
- `NeurIPS.cc/2026/Evaluations_and_Datasets_Track`
- `NeurIPS.cc/2026/Position_Paper_Track`

It reads paper titles, ordered authors, author profile IDs, venue names/IDs and submission numbers. It uses the forum ID extracted from NeurIPS links to connect the two sources; missing notes are looked up in batches of 100 IDs (with individual lookup fallback). Normalized-title matching is used if a NeurIPS paper lacks an OpenReview link.

OpenReview is authoritative for recognized track corrections. Its venue information can fill weak or missing presentation labels; conflicting stronger NeurIPS presentation evidence is retained and logged. Papers confirmed by OpenReview to belong to other venues are excluded. NeurIPS papers not confirmed as accepted by OpenReview are flagged rather than automatically discarded. OpenReview-only acceptances are recorded for review rather than silently assumed to have a conference presentation.

The saved notebook reports 9,003 papers across the three target tracks, all readable on OpenReview, with no reconciliation issues in that execution.

| Track | Oral | Spotlight | Poster | Total |
|---|---:|---:|---:|---:|
| Main | 113 | 291 | 7,492 | 7,896 |
| Evaluations & Datasets | 15 | 32 | 923 | 970 |
| Position | 5 | 11 | 121 | 137 |
| Total | 133 | 334 | 8,536 | 9,003 |

The same execution reports 139 exclusions (87 Journal, 36 Bridging the Future, 16 MLRC). Four papers required page-based location fallback and still lacked poster session, board and time information.

### 4.2 Author data and affiliations

The author table has one row per paper-author occurrence, preserving author order. OpenReview supplies names and profile IDs wherever available; otherwise the conference list supplies names. The conference-listed affiliations are parsed separately and joined to the ordered author list by normalized name, with positional fallback when list lengths coincide.

OpenReview profiles are retrieved in batches of 500 and cached. An employment-history entry is considered current if its start year is absent or is no later than the processing year, and its end year is absent or no earlier than that year. Concurrent appointments are kept, separated by a pipe, with open-ended appointments first.

Affiliation priority in the *scraping notebook* is:

1. Active employment or educational entries from OpenReview profile history.
2. Conference-listed affiliation when no current profile entry exists or the profile is unavailable.
3. Most recent past profile entry when neither a current entry nor a conference-listed affiliation is available; marked as not current.
4. Blank when neither source supplies usable information.

The data preserves the distinction between `current_affiliation` and `neurips_listed_affiliation`, along with `affiliation_source`, `affiliation_is_current` and `author_list_source`.

Saved scraper output: 49,403 paper-author rows, 34,095 distinct author name strings, 36,853 referenced OpenReview profiles, and 36,851 profiles retrieved. Distinct names should not be interpreted as verified unique individuals.

## 5. Singapore institution filtering

Notebook: [filter_by_affiliation.ipynb](https://github.com/zykhoo/Singapore-NeurIPS2026/blob/main/filter_by_affiliation.ipynb).

The filtering stage reads the conference-wide `papers.csv`, `authors.csv` and the institution dictionary `affiliations.csv`. This is a local pandas/regex operation, so it does not require OpenReview credentials or requests to the conference site.

### 5.1 Institution dictionary

| Column | Purpose |
|---|---|
| organization | Canonical organization name, also used for name matching. |
| aliases | Alternate names and acronyms; separate variants with semicolons. |
| domains | Institution domain names (including subdomains); separate with semicolons. |
| exclude | Confusable names to exclude from matching; separate with semicolons. |

Name matching uses word boundaries and accent folding. Most names are matched case-insensitively, while short uppercase acronyms (up to five characters) are treated case-sensitively to reduce false positives. The notebook also supports domain matching when the corresponding affiliation/domain data are present. The helper `find_affiliations("term")` lists observed strings, row frequencies and matched organizations to help refine aliases and exclusions.

### 5.2 Which affiliation is used?

Both current and conference-listed affiliations are supported, with independent switches:

```python
MATCH_CURRENT = False
MATCH_CONFERENCE = True
```

**These are the actual settings in the committed filtering notebook and its saved Singapore output.** Therefore that execution uses conference-listed affiliations, not an author's current OpenReview employment history. Its 1,255 matches were all marked `conference`. OpenReview still provides ordered authors and metadata upstream.

If both switches are enabled, an author can qualify through either source. That would change the definition and possibly the resulting paper counts. The `matched_via` field indicates the matching source. The published website's footer describes either source as eligible; the saved notebook execution demonstrates conference-only matching, but the exact configuration used to generate the deployed CSV snapshot is not fully recoverable from the committed files (see section 9).

### 5.3 Paper-level inclusion and counting

Include a paper when at least one author matches at least one target organization. Multiple matching authors and multiple institution matches are permitted.

- `matched_authors.csv` records author and organization matches, with source information.
- Group by `paper_id` to produce one paper row, a set of organizations, a count of distinct author positions matched, and a list of matching authors.
- Merge with the original paper metadata and full ordered author list.
- For institution-level paper statistics, deduplicate each organization–paper pair first. For the overall unique-paper count, deduplicate by paper ID alone.

The saved notebook execution reports 562 unique papers and 1,255 author-match rows. The saved institution counts are NUS 273, NTU 261, A*STAR 40, SMU 38 and SUTD 28. This historical output is distinct from the published website counts in section 1.

## 6. Files and data schema

| Repository file | Role |
|---|---|
| `neurips2026_papers_authors.ipynb` | Conference-wide scraping and OpenReview enrichment. |
| `papers.csv` | One record per conference paper. |
| `authors.csv` | One record per paper-author occurrence. |
| `affiliations.csv` | Configurable organization dictionary. |
| `filter_by_affiliation.ipynb` | Institution matching, paper selection and summary. |
| `matched_papers.csv` | Website-ready paper records including organizations, matched authors and all authors. |
| `matched_authors.csv` | Website-ready author–organization match records. |
| `index.html` | Static HTML, CSS and JavaScript frontend. |
| `README.md` | Existing brief usage instructions. |

Key paper fields include `paper_id`, `title`, `track`, `status`, `location`, `poster_session`, `poster_start_local`, `poster_end_local`, `poster_number`, `room`, `neurips_url`, and `openreview_url`. The scraper also collects submission number, OpenReview venue and provenance fields. The final enriched wide output includes the full author list.

Key author fields include `paper_id`, `author_order`, `author_name`, `openreview_profile`, `current_affiliation`, `affiliation_detail`, `country`, `affiliation_is_current`, `affiliation_source`, `neurips_listed_affiliation`, and `author_list_source`.

The notebooks additionally generate audit and analysis files in their output directories: `excluded_papers.csv`, `openreview_reconciliation.csv`, `papers_with_authors.csv`, `neurips2026.xlsx`, `summary_by_organization.csv`, and `by_affiliation.xlsx`.

## 7. Website implementation

The static website is hosted on GitHub Pages. It reads the two matched CSV files, displays paper titles, presentation statuses, tracks, institutions, local poster times and board numbers, and highlights authors whose affiliations matched. It links to the corresponding NeurIPS and OpenReview pages. Long author lists can be expanded.

Visitors can choose institutions and presentation type or search titles, authors and sessions. The displayed counts derive from the published data. The site allows filter state to be shared through query parameters, for example:

- [NUS or NTU oral papers](https://zykhoo.github.io/Singapore-NeurIPS2026/?inst=NUS,NTU&status=oral)
- [Search for diffusion](https://zykhoo.github.io/Singapore-NeurIPS2026/?q=diffusion)

The existing README identifies the `SITE` configuration within `index.html` for the footer date and institution codes and colors. No server-side scraper or API credentials are needed by visitors.

## 8. How to reproduce or update

### Full scrape

Use a Python environment with Jupyter and the notebook dependencies.

```bash
git clone https://github.com/zykhoo/Singapore-NeurIPS2026.git
cd Singapore-NeurIPS2026
python -m pip install jupyter requests pandas beautifulsoup4 tqdm openreview-py openpyxl tzdata
jupyter notebook
```

1. Open the scraping notebook and run the setup and NeurIPS scraping cells.
2. Authenticate to OpenReview when prompted (or provide `OPENREVIEW_USERNAME` and `OPENREVIEW_PASSWORD` as environment variables; never commit credentials).
3. Run the OpenReview reconciliation, profile retrieval and export cells.
4. Inspect warnings, excluded papers, reconciliation reports and field completeness. Ensure the final paper table reflects reconciliation before proceeding; the committed notebook writes its narrow paper CSV before the OpenReview reconciliation stage.
5. Ensure `neurips2026_output/papers.csv` and `neurips2026_output/authors.csv` represent the same execution.

### Refilter existing data without scraping

The repository stores copies of the conference-wide CSVs at the root, while the filtering notebook expects them under `neurips2026_output/`. To reuse the checked-in copies:

```bash
mkdir -p neurips2026_output
cp papers.csv authors.csv neurips2026_output/
```

Alternatively, change the notebook's `DATA` path to the directory holding both input tables. Restore the appropriate Singapore institution dictionary first (section 9). Confirm the desired matching flags. Run the filtering notebook top to bottom. Review `neurips2026_output/by_affiliation/summary_by_organization.csv` and spot-check author matches.

### Publish

1. Back up the existing published CSVs.
2. Copy both validated matched outputs into the repository root, replacing the corresponding files together.
3. If the data collection date or display configuration changed, edit the relevant `SITE` settings in the HTML.
4. Preview locally with `python -m http.server 8000` and visit http://localhost:8000/. Opening the HTML using file:// may prevent CSV loading.
5. Inspect totals, institution filters, presentation filters, search, author order/highlighting and external links.
6. Commit the updated data/configuration and allow GitHub Pages to rebuild. Verify the public website after deployment.

## 9. Reproducibility issues and recommended maintenance

The following are observations or recommended fixes, not changes already made to the repository.

- **Restore the Singapore configuration.** The currently committed `affiliations.csv` contains demonstration organizations (Google, MIT, CMU and University of Washington), not the five Singapore institutions in the saved results. The original Singapore aliases and exclusion list therefore cannot be independently reproduced from that file. Restore the exact dictionary used for the published snapshot; do not simply rerun using the current example.
- **Align the website methodology with the export.** The committed filter uses conference-only matching, while the website describes current or conference affiliations. Document the actual flags used to create the deployed CSVs, then align the footer.
- **Retain version-specific counts.** The saved filtering notebook reports NTU 261, whereas the live website shows NTU 260. Both report 562 unique papers. The reason for the one-paper institution difference was not established. Archive the exact input data, affiliation dictionary and final outputs together.
- **Export the final reconciled paper table.** The narrow `papers.csv` is saved before the OpenReview reconciliation; the final wide file is generated afterwards. Add an explicit final `papers[PAPER_COLS].to_csv(...)` so changes, exclusions and submission numbers are carried through to the filter input.
- **Clear authentication outputs before committing notebooks.** The saved scraping notebook contains authentication-related cell output. Clear that output and avoid committing credentials, verification codes, tokens and private profile data.
- **Handle empty results.** The filtering notebook's export block is conditional on nonempty matches. Ensure an empty run writes empty outputs or exits with a clear error, rather than inadvertently leaving a previous export available for deployment.
- **Record processing settings.** Store the scrape date, affiliation-matching flags, dictionary version, dependency versions and the source/output checksums in a run manifest for reproducibility.

## 10. Limitations

- Conference-listed and OpenReview current affiliations are self-reported and may be incomplete, outdated or inconsistent with the final paper PDF. Conference affiliation is a proxy for a paper's institutional affiliation, not proof of employment during the entire research period.
- Regex/alias matching can produce missed or false matches; acronym and exclusion rules mitigate but do not eliminate this.
- Mapping by normalized title or author name can introduce collisions; positional matching is a fallback, not independent identity confirmation.
- The subset is restricted to the five selected institutions, and does not claim exhaustive coverage of every Singapore-affiliated organization or every NeurIPS event.
- Schedule metadata may be missing, uncertain or revised by organizers; a poster session associated with an oral or spotlight paper is not necessarily its talk time.
- Institution counts overlap because papers can involve multiple institutions. Author-match rows are not unique individual researchers.
- The website is a snapshot and does not automatically incorporate subsequent source edits.

## 11. Source references

- [GitHub repository and README](https://github.com/zykhoo/Singapore-NeurIPS2026)
- [Scraping notebook, including saved run outputs](https://github.com/zykhoo/Singapore-NeurIPS2026/blob/main/neurips2026_papers_authors.ipynb)
- [Affiliation filtering notebook, including saved run outputs](https://github.com/zykhoo/Singapore-NeurIPS2026/blob/main/filter_by_affiliation.ipynb)
- [Committed affiliation configuration](https://github.com/zykhoo/Singapore-NeurIPS2026/blob/main/affiliations.csv)
- [NeurIPS 2026 OpenReview group](https://openreview.net/group?id=NeurIPS.cc/2026)
- [NeurIPS conference CSV export](https://neurips.cc/Downloads/2026)
- [NeurIPS virtual schedule JSON](https://neurips.cc/static/virtual/data/neurips-2026-orals-posters.json)
- [Published website](https://zykhoo.github.io/Singapore-NeurIPS2026/)

This documentation is based on inspection of the public GitHub notebook previews, repository README, affiliation configuration and live website. The notebooks were not rerun and the exact historical alias dictionary and manual edits (if any) to the deployed files were not independently verified.
