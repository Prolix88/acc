# Reading and checking the ACC anchors

The [README timeline](README.md#anchors) presents the coordinates. The [anchor ledger](data/anchors.json) preserves the evidence and working for each row. Use its stable `id` to identify a row across editions. The numbers in `nominal_projection` are calculation outputs before display rounding. Keep `source_expression` with them if you reuse a row.

| Evidence received | How it was placed |
| --- | --- |
| Elapsed time in a cosmic model | Place its published elapsed estimate near the conventional origin. Example: MoM-z14 at approximately 280 million years. The underlying observation is a spectrum and redshift; the age is inferred, not directly read off the spectrum. |
| Geological age quoted as lookback | For the broad educational projection subtract it from the nominal coordinate of 2026 CE, then round. Example: 13,797,312,026 minus 4,567,300,000 gives 9,230,012,026 nominally, displayed as **≈ 9 230 000 000 ACC**. Separately, subtracting from the physical Planck estimate gives about 9.23 billion years of modelled cosmic age. The close results at this scale do not make those operations equivalent. |
| Calibrated BP or years b2k | Use the stated reference rather than the year of this edition. Calibrated BP uses 1950 CE; b2k uses 2000 CE. The ice-core Holocene boundary is thus nominally 13,797,312,000 minus 11,700, or **≈ 13 797 300 300 ACC**. Raw radiocarbon ages must not be treated as calibrated dates. |
| Approximate terrestrial lookback cited without a civil origin | Use the modern reference only to display a rounded pedagogical position. Preserve source-specific uncertainties and avoid interpreting differences smaller than the evidence can support. |
| Recorded or approximate civil date | Convert the year via the annual convention. For a BCE year number N, astronomical Y is 1 − N; then add 13,797,310,000. For Apollo 11, 1969 becomes **13 797 311 969 ACC**. Preserve “20 July 1969” as the original date. An approximate 1455 remains approximate after conversion. |

Earth-relative rows use a calendar reference for display. If the task is to estimate physical time since the Big Bang, use the [cosmological fit and its uncertainty](docs/science.md).

## What the date means

The ledger’s `kind` selects the calculation or input reference. `date_shape` says what result the evidence supports:

| Date shape | What it describes |
| --- | --- |
| `nominal_origin`, `within_year` | The chosen zero, or a finer placement within its first year without pretending the year column records minutes. |
| `reference_year` | The civil year chosen as this edition’s reference. |
| `recorded_year` | A year supported at year-level precision, including a year established by tree-ring dating. |
| `estimate` | A representative placement rounded to the display grid; uncertainty stays with the source. |
| `process_span` | The extent of a process or period, such as the Sturtian glaciation. |
| `evidence_bracket` | Limits on the age of an event, object or deposit, such as the dated White Sands footprints. |
| `latest_bound` | No later than about the displayed year. Round the projected limit for display; use the original evidence for a strict bound. |

Sort spans by their earlier end. White Sands overlaps the Last Glacial Maximum span because the dates describe different things: footprints by a lake and the extent of ice sheets elsewhere. The Crab supernova is another case where the thing dated matters: 1054 is the year people recorded its light reaching Earth.

## The early writing anchors

**Signs and notation before writing.** Palaeolithic objects carry deliberately repeated sign sequences at least 40,000 years back. Gravettian art also shares distinctive graphic conventions across sites in what are now northern Spain and southern France. Recurrence tells us something about how people shared and preserved information; it does not, by itself, tell us what the signs meant. One proposed reading interprets certain marks beside animals as seasonal notation, but that reading is disputed. These practices long predate the Neolithic Vinča signs. Neither resemblance nor chronology establishes a line of descent. [Palaeolithic sign sequences](https://pmc.ncbi.nlm.nih.gov/articles/PMC12956821/) · [Gravettian graphic conventions](https://pmc.ncbi.nlm.nih.gov/articles/PMC7592797/) · [Seasonal-notation proposal](https://doi.org/10.1017/S0959774322000415) and [critique](https://www.cambridge.org/core/journals/cambridge-archaeological-journal/article/evaluating-the-evidence-for-lunar-calendars-in-upper-palaeolithic-parietal-art/33D4BE1ACD91E3B01A5B2ED83015D36B) · [Vinča sign system](https://aquila.usm.edu/fac_pubs/19309/)

**Uruk and the early written record.** By about 3300 BCE (about 6700 HE), tablets from Uruk preserve early Mesopotamian accounts using numbers and signs. They anchor the emergence of writing there, not the first use of signs or a single moment when signs began to record language. The British Museum's beer-ration tablet is one later object, dated around 3100–3000 BCE (about 6900–7000 HE). [Uruk IV account tablet](https://cdli.earth/artifacts/1024) · [Seals and signs before and alongside proto-cuneiform](https://www.cambridge.org/core/journals/antiquity/article/seals-and-signs-tracing-the-origins-of-writing-in-ancient-southwest-asia/B3C2D400F3F80A7A0162D9035C9C2804) · [Beer-ration tablet](https://artsandculture.google.com/asset/the-first-writing-counting-beer-for-the-workers/fgF9ioy89DC2Uw)

**A near-contemporary record in Egypt.** Tags and vessels from tomb U-j at Abydos preserve early Egyptian inscriptions, commonly placed around 3300–3200 BCE. The [footnote on the Uruk row](README.md#traces-of-human-lives) distinguishes the proposed readings of the early tags from the clearer wording on Ka’s later jar. Contact with Mesopotamia makes influence possible, including the idea of using signs to record information, but the evidence does not establish that Egypt borrowed the script. The overlapping dates are a reason to compare the records, not to read them as a proven sequence of transmission. [The origins of Egyptian writing](https://academic.oup.com/edited-volume/43506/chapter/364131674)
