# Thomas John Shanahan

**Applied AI research and engineering**

New Jersey, open to relocating · [LinkedIn](https://www.linkedin.com/in/thomas-shanahan-412361429/) · [X](https://x.com/Tee201_) · [ORCID](https://orcid.org/0009-0002-8914-5603) · [Papers](https://hexagonmath.org/search?q=Thomas+Shanahan) · [Film](https://youtu.be/NYOOq7Ewek4)

I have been building with AI since late 2024. My work covers archaeology, mathematics, drones, freshwater science and software for small businesses. Earthworks I found in public laser scans are now in official records in four countries, and Fields Medalist Terence Tao has merged four of my contributions to a public catalog of mathematical constants.

## Projects

| Project | What it is | Type |
|---|---|---|
| **[LiDAR Archaeology ML](#lidar-archaeology-ml)** | Finding unrecorded earthworks in laser scans of Europe | Machine learning |
| **[LiDAR Survey Drone](#lidar-survey-drone)** | A 6.3 kg quadcopter built to map the ground under forest | Hardware |
| **[Lake George](#lake-george)** | A field lab on the water and 46 years of lake data | Research |
| **[Ramsey Theory and Lean 4 Proofs](#ramsey-theory-and-lean-4-proofs)** | Four contributions merged by Terence Tao, nine preprints | Mathematics |
| **[Vesuvius Challenge ML](#vesuvius-challenge-ml)** | Reading charred Roman scrolls without opening them | Machine learning |
| **[Mineral Exploration](#mineral-exploration)** | Catching errors in the drill records geologists rely on | Research |
| **[Short Films](#short-films)** | Real laser scans, relit, animated and scored | Film |
| **[BackflowLeads](#backflowleads)** | Turning city violation records into contractor leads | Business |
| **[HVAC, Plumbing and Fire Protection](#hvac-plumbing-and-fire-protection)** | Leads, prospect lists and a company acquisition study | Client work |
| **[Insurance Commission Checker](#insurance-commission-checker)** | Finding missing or reduced commission payments | Client work |
| **[Recruiting Research](#recruiting-research)** | A candidate search system, trackers and a CRM prototype | Client work |
| **[Agent Infrastructure](#agent-infrastructure)** | Shared tasks and hard limits for AI coding agents | Workflow |
| **[MLB Strikeout Model](#mlb-strikeout-model)** | Forecasting how many batters a pitcher will strike out | Forecasting |
| **[Neon Village](#neon-village)** | A finished idle game in Unreal Engine 5 | Game |
| **[Diamond Dugout](#diamond-dugout)** | A coaching app used through a full high school season | App |

---

## LiDAR Archaeology ML

- Identified **more than 50 unknown, unrecorded or misrecorded earthworks** in public laser scans, 32 of them now in official records and maps in England, Germany, France and Norway.
- Found a burial mound in Lower Saxony that was [completely unknown until I sent it in](https://github.com/tee-20190/lidar-discoveries/tree/main/discoveries/D04-schaumburg-burial-mound) and now has its own official site number.
- Set up a joint pilot with district archaeologist [Dr. Daniel Lau](https://www.schaumburgerlandschaft.de/archaeologie/mitarbeitende/) covering his office's entire area, **2,177 square kilometers of Germany**, which nine of my models have already scanned.

## LiDAR Survey Drone

- The first prototype is **95% built and almost ready for flight over terrain**: a 950 mm carbon-fiber quadcopter, 6.3 kg with its battery, sized for 30-minute flights about 20 meters above the treetops.
- It is designed to fly two crossing grids with a 1,535 nm dual-return laser scanner, so the same patch of soil is seen from opposite sides through different gaps in the leaves, with a modeled height precision of about **2 centimeters**.
- I built the engineering model and the point-cloud software in Python, and the design works out to **10.8 hectares mapped per day under 95% canopy** on three batteries.

## Lake George

- Built a small wet lab on Warner Bay that covers **conductivity, plankton microscopy and dock temperature**, with the meter calibrated before every outing.
- Went through 46 years of [public water chemistry](https://search.dataone.org/view/https%3A%2F%2Fpasta.lternet.edu%2Fpackage%2Fmetadata%2Feml%2Fedi%2F2503%2F1) and the clarity record, and found that spring clarity has dropped at **all eight long-term stations**.
- Ranked 177 stream basins by expected saltiness and matched the real order at 15 stream mouths the model had never seen, with a **rank correlation of 0.868**.

## Ramsey Theory and Lean 4 Proofs

- Fields Medalist **Terence Tao merged four of my contributions** into [a public catalog of mathematical constants](https://github.com/teorth/optimizationproblems/pulls?q=is%3Apr+author%3Atee-20190+is%3Amerged), and five other people have since built on or improved them.
- Hold the best lower bounds listed there for [K8](https://teorth.github.io/optimizationproblems/constants/89e.html) and [K9](https://teorth.github.io/optimizationproblems/constants/89g.html) Ramsey multiplicity as of December 30, with the K9 bound about **two quadrillion times** the classical one from 1935.
- [Answered the two open parts](https://hexagonmath.org/2612.10804v1) of a problem posed by Bernshteyn and Kostochka and proved the main results in about **8,000 lines of Lean 4**, accepted by [three separate proof checkers](https://github.com/tee-20190/binary-dp-coloring-gap-lean/blob/main/comparator.log).

## Vesuvius Challenge ML

- Built a pipeline from raw CT scan to readable ink that recovered **all five letter groups** [another researcher had published](https://scrollprize.substack.com/p/both-halves-of-pherc-846-give-up) for one scroll.
- Matched the [published ink map](https://github.com/brkzak/Pherc0846B_submission) at [**0.999985 correlation**](https://github.com/tee-20190/vesuvius-lab/blob/main/research/FINDINGS.md#before-the-ledger-21-to-29-november) over 20.8 million pixels on a home CPU.
- Reassembled a scroll surface from six overlapping pieces in 97 seconds, rejecting a planted decoy and keeping **99.6% of the usable surface**.

## Mineral Exploration

- Recalculated **13 million drill-sample positions** from [Western Australia's public records](https://www.wa.gov.au/service/natural-resources/mineral-resources/access-company-mineral-drillhole-and-surface-geochemistry-database) and found 43,207 pairs recorded farther apart than the drill could have traveled.
- Traced much of it to how compass bearings were being interpolated, then predicted **1,718 of 1,726 impossible pairs** in new reports with four false alarms in about a million.
- Built a 3D Gaussian process for forecasting ore grades that had lower error than simple kriging at **21 of 22 mines** in a sealed test.

## Short Films

- Made **five short films from real laser scans**, each with an original score: [Ground Truth](https://youtu.be/NYOOq7Ewek4), Low Sun, Returns, [A House Made of Light](https://x.com/Tee201_/status/2131834073723347315) and The Other Map.
- Returns paints a forest in point by point, then lifts it away to show the burial mounds underneath.
- Also cut six explainers, including [a one-minute tour of the search](https://x.com/Tee201_/status/2113063323390427225) and a LiDAR demo for mining.

## BackflowLeads

- Founded and built a company that turned scattered city violation records into lists contractors can act on, starting with **27,185 Queens buildings** matched to tax records.
- Requested backflow records that cities do not post online, and two jurisdictions released **more than 77,000 device records** between them.
- Published an index of what **12 jurisdictions** release, charge for or refuse.

## HVAC, Plumbing and Fire Protection

- Turned 682 raw city records into **232 open sprinkler and standpipe leads** across all five boroughs of New York.
- Ranked 38 Queens buildings by likely job size and found a manager or contact for 34 of them, which the contractor called **"amazing."**
- Built a database of 249 plumbing firms for a buyer, ranked 26 targets and ran one deal through **1,620 financing scenarios**.

## Insurance Commission Checker

- Built an AI tool that reads monthly commission reports and lists payments that stopped, shrank or were never credited, with **93 items to check** on its first live run.
- An early version read **58,524 rows** of the brokerage's real records in about seven seconds and matched the report's own total to the cent.
- A companion checker for insurance carrier statements caught **all 104 planted errors** in test data with no false alarms.

## Recruiting Research

- Built a candidate search system that took **294 public profiles down to 91 ranked candidates** across three manufacturing searches, using free search tools.
- Delivered three Excel trackers with a fit ranking, possible concerns, a profile link and **a separate message for every candidate**.
- Prototyped a recruiting CRM loaded with all 294 profiles, which passed **14 automated tests and 17 browser checks**.

## Agent Infrastructure

- Built a TypeScript MCP server that gives Claude Code and Codex **one shared task list** and stamps every finding with the agent that submitted it.
- Built a guard that keeps agents out of protected files and ran it through **1.12 million generated test calls** without a crash.
- Turned 428,466 log events from nine sources into a day-by-day project history, with a second model checking **7,989 written claims** against it.

## MLB Strikeout Model

- Models a start in two parts, how many batters a pitcher will face and how often he strikes one out, using **empirical Bayes rates and a beta-binomial**.
- Shows why workload matters: with the same six-strikeout average, uneven outings raise the chance of ten from **9.4% to 17.7%**.
- An early version cut probability error by **7.4%** against the league average on 4,859 starts from the 2025 season.

## Neon Village

- A finished idle game, designed and built solo in **Unreal Engine 5**.
- Players restore a ruined street, automate its machinery, then reset and climb again.
- Built between April and September 2026 alongside the research and client work.

## Diamond Dugout

- A Next.js coaching app for **practice plans, pitch counts and lineups**, which I used all season as a head freshman baseball coach.
- Has pitch-count limits built in to protect young arms.
- Works offline at the field and launched with **245 automated tests**.
