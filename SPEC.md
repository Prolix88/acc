# ACC notation and versioning

## Year numbering

For dates in the Common Era, add **13 797 310 000** to the year. So **2026 CE becomes 13 797 312 026 ACC**. If the date is Gregorian, the month and day stay the same.

For earlier dates, count backwards from 1 CE:

| Civil year | ACC year |
| --- | --- |
| 1 CE | 13&nbsp;797&nbsp;310&nbsp;001 |
| 1 BCE | 13&nbsp;797&nbsp;310&nbsp;000 |
| 2 BCE | 13&nbsp;797&nbsp;309&nbsp;999 |

The rule is called `acc-annual-v1`. To calculate it from a BCE year, subtract the BCE number from 1, then add the same offset. This is equivalent to using astronomical year numbering with Gregorian dates extended backwards: 1 BCE is year 0, and 2 BCE is year −1. The [scientific reference](docs/science.md) explains the scale behind the offset.

The calendar starts at **0 ACC**, its chosen origin near the hot Big Bang. We cannot assign that origin an observed instant. Keep the date, calendar and precision reported by your source; an ACC year by itself does not specify a time of day.

The Holocene Era (HE) uses the same year-counting rule with an offset of **10 000** instead. For example, 2026 CE becomes **12026 HE**, and 10,001 BCE becomes **0 HE**. The resemblance between present-day HE years and the endings of ACC years is deliberate. To find HE for any year, use its own rule. The [Greenland ice-core anchor](README.md#traces-of-human-lives) describes the geological boundary, which is separate from the calendar convention.

## Reading and preserving records

Use the original evidence to determine what kind of date a coordinate represents. Preserve its units, reference and uncertainty. A span of activity, a bracket on an age and a one-sided bound make different claims. The [anchor guide](anchors.md) defines how those distinctions appear in the ledger and timeline.

Include the era version where labels must remain unambiguous across editions. A new scientific fit can be adopted while the annual offset stays fixed. If a later edition changes the offset, assign it a new era version and document how to translate the labels. Keep earlier labels readable under their own version.
