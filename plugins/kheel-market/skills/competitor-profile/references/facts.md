# The facts

The facts a profile holds, in the order a competitor file lists them. In Kheel they are the competitor's `facts`
fields (named in brackets); all are text except headcount, a whole number.

| Fact | Means | Where to look | Write it as |
|---|---|---|---|
| **Website** (`website`) | The rival's main site. | Search; its own pages. | The URL. |
| **Legal name** (`legalName`) | The registered name of the business behind it, where it differs from the product's. | Company registry; the site's terms, privacy policy or footer. | As registered, with the registry in the sources. |
| **Founded** (`founded`) | When the business was founded (or the product launched, if that is what is known; say which). | Registry incorporation date; the site's about page; press. | A year, or a full date where known. |
| **Headquarters** (`headquarters`) | Where it is headquartered. | Registry; about or contact page. | City, country. |
| **Ownership** (`ownership`) | Who owns it: publicly listed, privately held, venture-backed, private-equity-backed, a subsidiary of another business, or other (say what). | Filings; press; funding databases; the parent's site. | One of the six; for a subsidiary or other, name the owner. |
| **Capital raised** (`capitalRaised`) | Total external capital raised. | Press releases; filings; funding databases. | Amount with currency, and the latest round (*US$18m to date; Series A, 2025*). |
| **Valuation** (`valuation`) | Its last known valuation. | Filings for public companies; press for private ones. | Amount with currency, date and source; rarely public for private firms: leave empty rather than guess. |
| **Revenue** (`revenue`) | Its revenue. | Filings and annual reports; company statements; third-party estimates. | Amount with currency, period and basis (*ARR*, *FY2025 reported*, *estimate by …*). |
| **Headcount** (`headcount`) | Number of employees. | Filings; the site; professional networks. | A whole number; say in sources whether it is reported or counted, and when. |
| **Pricing model** (`pricingModel`) | How it charges. | Pricing page; documentation; reviews. | *Per user, monthly*, *per location, annual*, *usage-based*, *quote only*. |
| **Entry price** (`entryPrice`) | The cheapest paid way in. | Pricing page. | Amount with currency and unit (*NZ$29 per practitioner per month*); *free tier* or *quote only* where so. |
| **Support site** (`supportSite`) | Its help centre or documentation. | Its own pages. | The URL. |

**Sources** (`notes`) lists, for each fact or group of facts, where it came from and when it was read. **As at**
(`asAt`) is the date the set was true; a fact true at another date says so in the sources.

## Rules

- **Registries over directories.** A company registry or a filing settles legal name, founding and ownership; a
  directory's profile does not.
- **Company-reported figures say so.** "Over 10,000 clinics" is a claim; record it as the company's.
- **Estimates say whose.** A revenue or headcount estimate from a data provider is recorded as that provider's
  estimate, with its date, never as the figure.
- **Private companies often publish nothing.** An empty revenue or valuation with *not published; searched filings,
  press and the site on 2026-11-28* is a complete answer.
- **One figure, one period.** Do not mix this year's headcount with last year's revenue under one as-at date without
  saying so.
- **Changes are moves.** A new funding round, an acquisition, a price change or a change of ownership changes a fact
  and is also a move: log both.

## Errors to watch for

- Invented or remembered figures, especially revenue, valuation and capital raised.
- Currency or period dropped (*12m*).
- A product's launch date given as the company's founding, or the reverse, without saying which.
- A parent's headcount or revenue given for a subsidiary's product.
- A stale pricing page taken as current: check the date, or an archived copy.
- Facts filled in for ours, or for an alternative such as *doing it by hand*.
