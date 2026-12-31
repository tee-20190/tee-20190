# Thomas Shanahan

Applied AI research

New Jersey, open to relocating · [LinkedIn](https://www.linkedin.com/in/thomas-shanahan-412361429/) · [X](https://x.com/Tee201_) · [ORCID](https://orcid.org/0009-0002-8914-5603)

- **LiDAR archaeology:** 50+ confirmed unrecorded or unknown archaeological earthworks discovered and verified by archaeologists (multiple field visits). Worked with about 30 heritage offices across nine countries and three continents. Multiple research collaborations in progress.
- **Mathematics:** nine preprints, a Lean 4 proof, and four pull requests merged by Terence Tao into
  [teorth/optimizationproblems](https://github.com/teorth/optimizationproblems/pulls?q=is%3Apr+author%3Atee-20190+is%3Amerged).
- **Also working on:** the Vesuvius Challenge, checks of mineral-drilling data, and Lake George water science.

## LiDAR archaeology

I look for burial mounds and other earthworks in terrain data, using an adapted public detector and, more recently,
historical maps. The detector is tested against rules fixed in advance. Counts as of 23 December 2026.

- **Heritage records.** 32 additions to records, inventories and office GIS in England, France, Germany and Norway. Some are
  marked as tentative, and a record addition is not a confirmed discovery.
- **New sites.** Heritage professionals confirmed 14 locations as new to them or missing from their records, eleven of which
  are among the 32. Twelve are in Lower Saxony, Germany: four barrow locations, six earthwork, enclosure or trench locations,
  and the sites of two vanished farm buildings. Two are in Norfolk, England, recorded as possible Bronze Age round barrows.
  These are desk assessments; nothing has been excavated.
- **On the ground.** An archaeologist in Germany went out to a mound I had flagged and sent back a photograph. It was not in
  the local records and may be a burial mound, but its origin is not confirmed.
- **Sealed Dutch test.** On 1,641 km², at the same review workload, my adapted model found 623 of 932 registered barrows
  and the public [ADAF detector](https://doi.org/10.5281/zenodo.15848663) found 516 (+11.5 points, simultaneous 95%
  interval +7.4 to +15.5). This measures recall of known monuments, not discovery precision.
- **Danish test.** On 171 unseen areas, a later two-checkpoint system found 84.2% of 5,273 protected barrows, against
  72.2% for ADAF. Again, recall of known sites.
- **Where it fails.** The detector is nearly blind to one Danish survey campaign's overploughed mounds (1 of 242; ADAF found
  17). On mounds described as clear on the relief map, the two were similar (22 and 20 of 68). My first summary of this test
  was too broad because of a parser defect; this is the corrected account.

**See it:** [two-minute film](https://youtu.be/NYOOq7Ewek4) (figures as of 2 November) ·
[code and frozen protocols](https://github.com/tee-20190/ndsbarrow-adapt) ·
[two-minute check of the headline numbers](https://github.com/tee-20190/ndsbarrow-adapt/tree/main/demo) ·
[58 model checkpoints](https://doi.org/10.5281/zenodo.23862470) · preprints, not peer reviewed:
[November](https://doi.org/10.5281/zenodo.23874293), [October](https://doi.org/10.5281/zenodo.23352619)

## Mathematics

Nine AI-assisted preprints. None is refereed, and no mathematician has checked the proofs line by line yet. Independent
checks are very welcome.

### Where the results stand in teorth/optimizationproblems

Entries are starred there, which means provisional. Checked on 30 December 2026.

| Constant | My entry | Status |
|---|---|---|
| [89e](https://teorth.github.io/optimizationproblems/constants/89e.html), K₈ Ramsey multiplicity | lower bound 3.04 × 10⁻¹² | best listed |
| [89g](https://teorth.github.io/optimizationproblems/constants/89g.html), K₉ Ramsey multiplicity | lower bound 7.75 × 10⁻¹⁷ | best listed |
| [89f](https://teorth.github.io/optimizationproblems/constants/89f.html), three-color Ramsey multiplicity | exponent 2.11381 | improved to 2.11 by N. Tiruviluamala, building on it |
| [17c](https://teorth.github.io/optimizationproblems/constants/17c.html), three-color Ramsey numbers | base 19.19 | improved to 19.15 by G. Du and below 18.75 by N. Lebedev; Du adapts my framework, and Lebedev cites my 19.19 result |
| [89d](https://teorth.github.io/optimizationproblems/constants/89d.html), K₇ Ramsey multiplicity | lower bound 2.25 × 10⁻⁸ | improved by A. Benenson |

My upper bounds for K₈ and K₉ are also listed and have since been improved by others.

### Hypergraph coloring and graph densities

The first paper is formalized in Lean 4. The others come with finite checks in their repositories, which do not cover the
analytic proofs.

- **[Binary DP-coloring](https://github.com/tee-20190/binary-dp-coloring-gap)**
  ([Hexagon](https://hexagonmath.org/2612.10804v1), [DOI](https://doi.org/10.5281/zenodo.25735674)): answers the two remaining
  parts of Problem 1.19 of Bernshteyn and Kostochka. For even k, the minimum number of edges in a k-uniform hypergraph that
  is not 2-DP-colorable exceeds 2^(k−1) by at least a positive constant times k^(1/3), so the excess is unbounded. The
  minimum is 10 at k = 4. The [Lean proofs](https://github.com/tee-20190/binary-dp-coloring-gap-lean) use only the standard
  axioms and passed the Palomar Registry's
  [automated verification](https://github.com/PalomarRegistry/PalomarSubmission/actions/runs/52430153676). The cube-root rate
  builds on the published [teorth/pfr](https://github.com/teorth/pfr) formalization.
- **[Colorings with sparse intersections](https://github.com/tee-20190/b-simple-hypergraph-coloring)**
  ([Hexagon](https://hexagonmath.org/2612.10806v1), [DOI](https://doi.org/10.5281/zenodo.25735683)): counts valid assignments
  when edges share few vertices, and gains a factor log m over the earlier published degree bounds. It builds on an unrefereed
  manuscript of Lidia López Sanz, which already had a gain of this order for two colors, including when edges share at most
  one vertex.
- **[Bounded literal intersections](https://github.com/tee-20190/bounded-literal-hypergraph-degree)**
  ([Hexagon](https://hexagonmath.org/2612.10807v1), [DOI](https://doi.org/10.5281/zenodo.25735685)): a similar bound when
  constraints share few variable–value pairs.
- **[Fractional and multicolor Property B](https://github.com/tee-20190/multicolor-fractional-property-b)**
  ([Hexagon](https://hexagonmath.org/2612.10809v1), [DOI](https://doi.org/10.5281/zenodo.25735690)): removes the logarithmic
  loss from the earlier bounds for each fixed number of colors from three upward. It adapts a two-color argument of OpenAI
  Codex and Cinna Davis.
- **[Strong commonness on subdivisions](https://github.com/tee-20190/unpadded-common-non-sidorenko)**
  ([Hexagon](https://hexagonmath.org/2612.10808v1), [DOI](https://doi.org/10.5281/zenodo.25735688)): for each fixed number of
  colors, long subdivisions of K₄ that pass the multicolor density inequality with that many colors but fail Sidorenko's
  inequality. The failure uses an unrefereed theorem of Li and Xu.
- **[Three-color Ramsey multiplicity](https://github.com/tee-20190/three-color-ramsey-multiplicity)**
  ([Hexagon](https://hexagonmath.org/2612.11694v1), [DOI](https://doi.org/10.5281/zenodo.25735692)): at least a fraction
  8.28^(−t²) of t-sets is monochromatic, for all sufficiently large t.

### Ramsey theory

Three preprints with exact-arithmetic certificates. None is formalized. Each repository has a program that rechecks the finite
computations.

- **[Multicolor diagonal Ramsey bounds](https://github.com/tee-20190/multicolor-diagonal-ramsey-bounds)**
  ([Hexagon](https://hexagonmath.org/2612.06657v1), [DOI](https://doi.org/10.5281/zenodo.25576159)): R(k,k,k) < 19.19^k for
  all sufficiently large k, plus bounds for four and five colors. The classical bound is 27^k, and the lowest earlier report I
  found is 19.96^k, also unrefereed.
- **[Lower bounds for Ramsey multiplicity](https://github.com/tee-20190/ramsey-multiplicity-lower-bounds)**
  ([Hexagon](https://hexagonmath.org/2612.07944v1), [DOI](https://doi.org/10.5281/zenodo.25575626)): improves the constant in
  Conlon's 2012 bound from 2.18058 to 2.146355, with new bounds for cliques on 7 to 10 vertices.
- **[Upper bounds for Ramsey multiplicity](https://github.com/tee-20190/ramsey-multiplicity-upper-bounds)**
  ([Hexagon](https://hexagonmath.org/2612.07050v1), [DOI](https://doi.org/10.5281/zenodo.25575628)): new bounds for cliques on
  8 to 16 vertices, and strict local optimality of the known construction for 7.

## Other work

- **Vesuvius Challenge:** Built a raw-CT-to-reading pipeline, recovering the five published letter groups on PHerc. 846B in a known-answer test within a week. In a later end-to-end test, project-grown surfaces on PHerc0846B, read by stock reader-v3, carried all 13 awarded letter groups. Trained a 15.8M-parameter 3D ResUNet for ink detection; on one unseen PHerc0139 window, its AP was 0.6765, with performance varying across windows. No prize or new text claimed.
- **Mineral exploration:** checked 13 million drill-sample positions in Western Australia's public database and found 43,207
  pairs of neighboring samples recorded farther apart than the drill could have traveled.
- **Lake George, New York:** cut two-week lake-level forecast error by 11.6% against the best simple model, across 7,582
  held-out forecasts covering 21 years.
- **Financial services:** Built offline-first statement reconciliation with human exception review, a bitemporal ledger and companion portals, plus a bilingual voice-agent prototype tested with synthetic data.
- **Contractor and recruiting projects:** Built public-data prospecting and diligence workbooks, recruiting sourcing workflows, a Git-backed talent graph and a browser-tested CRM slice.
- **Neon Village:** Built an idle-simulation prototype.
- **MCP task ledger:** Built a TypeScript MCP task ledger with identity and provenance checks; 1.12 million simulated guard tests produced zero bypasses in that test.
- **Pitcher strikeout and closing-line engine:** Used pitch-tracking data, SQLite and multi-book lines; tested across 4,859 starts per season and retired after a 208-row forward ledger and closing-line tests showed no long-term durable edge.
- **Coaching app:** Built an offline-ready Next.js coaching app in 48 hours with 245 tests; it was used all season.
  - 
Head freshman baseball coach at a public high school in New Jersey.

## Software and modeling

