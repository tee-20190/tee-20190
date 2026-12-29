# Thomas Shanahan

I direct AI agents on research problems where the answer can be checked. So far that means finding archaeological sites
in airborne laser scans, and computer-assisted proofs in combinatorics. I set the questions and decide what counts as
evidence. The agents write the code, and in the maths work they also produced the proofs.

New Jersey, open to relocating · [X](https://x.com/Tee201_) · [ORCID](https://orcid.org/0009-0002-8914-5603)

## Hypergraph colouring and graph densities (December 2026)

Six AI-assisted preprints. They are unrefereed and await independent human review. The first is formalized in Lean 4. The
others come with finite checks in their repositories, which do not cover the analytic proofs.

- **[Binary DP-colouring](https://github.com/tee-20190/binary-dp-coloring-gap)**
  ([DOI](https://doi.org/10.5281/zenodo.25735674)): answers the two remaining parts of Problem 1.19 of Bernshteyn and
  Kostochka. For even k, the minimum number of edges in a k-uniform hypergraph that is not 2-DP-colourable exceeds 2^(k−1) by at
  least a positive constant times k^(1/3), so the excess is unbounded. The minimum is 10 at k = 4. The [Lean proofs](https://github.com/tee-20190/binary-dp-coloring-gap-lean) use only
  the standard axioms. The cube-root rate builds on the published [teorth/pfr](https://github.com/teorth/pfr) formalization.
- **[Colourings with sparse intersections](https://github.com/tee-20190/b-simple-hypergraph-coloring)**
  ([DOI](https://doi.org/10.5281/zenodo.25735683)): counts valid assignments when edges share few
  vertices, and gains a factor log m over the earlier published degree bounds. It builds on an unrefereed manuscript of
  Lidia López Sanz, which already had a gain of this order for two colours, including when edges share at most one vertex.
- **[Bounded literal intersections](https://github.com/tee-20190/bounded-literal-hypergraph-degree)**
  ([DOI](https://doi.org/10.5281/zenodo.25735685)): a similar bound when constraints share few
  variable–value pairs.
- **[Fractional and multicolour Property B](https://github.com/tee-20190/multicolor-fractional-property-b)**
  ([DOI](https://doi.org/10.5281/zenodo.25735690)): removes the logarithmic loss from the
  earlier bounds for each fixed number of colours from three upward. It adapts a two-colour argument of OpenAI Codex and
  Cinna Davis.
- **[Strong commonness on subdivisions](https://github.com/tee-20190/unpadded-common-non-sidorenko)**
  ([DOI](https://doi.org/10.5281/zenodo.25735688)): for each fixed number of colours, long subdivisions of K₄ that pass the
  multicolour density inequality with that many colours but fail Sidorenko's inequality. The failure uses an unrefereed theorem of Li and Xu.
- **[Three-colour Ramsey multiplicity](https://github.com/tee-20190/three-color-ramsey-multiplicity)**
  ([DOI](https://doi.org/10.5281/zenodo.25735692)): at least a fraction 8.28^(−t²) of t-sets is
  monochromatic, for all sufficiently large t.

## Ramsey theory (December 2026)

Three preprints with exact-arithmetic certificates. They are unrefereed, no mathematician has checked the proofs line by
line yet, and none is formalized. Each repository has a `verify_all.py` that rechecks the finite computations.
Independent checks are very welcome.

- **[Multicolor diagonal Ramsey bounds](https://github.com/tee-20190/multicolor-diagonal-ramsey-bounds)**
  ([DOI](https://doi.org/10.5281/zenodo.25576159)): R(k,k,k) < 19.19^k for all sufficiently large k, plus bounds for
  four and five colors. The classical bound is 27^k, and the lowest earlier report I found is 19.96^k, also unrefereed.
- **[Lower bounds for Ramsey multiplicity](https://github.com/tee-20190/ramsey-multiplicity-lower-bounds)**
  ([DOI](https://doi.org/10.5281/zenodo.25575626)): improves the constant in Conlon's 2012 bound from 2.18058 to
  2.146355, with new bounds for cliques on 7 to 10 vertices.
- **[Upper bounds for Ramsey multiplicity](https://github.com/tee-20190/ramsey-multiplicity-upper-bounds)**
  ([DOI](https://doi.org/10.5281/zenodo.25575628)): new bounds for cliques on 8 to 16 vertices, and strict local
  optimality of the known construction for 7.

## LiDAR archaeology (since September 2026)

I look for burial mounds and other earthworks in terrain data, using an adapted public detector and, more recently,
historical maps. The detector is tested against rules fixed in advance. Counts updated 23 December 2026.

- **New sites.** Heritage professionals confirmed 14 locations as new to them or missing from their records. Twelve are in
  Lower Saxony, Germany: four barrow locations, six earthwork, enclosure or trench locations, and the sites of two
  vanished farm buildings. Two are in Norfolk, England, recorded as possible Bronze Age round barrows. These are desk
  assessments; nothing has been excavated.
- **Heritage records.** 32 additions to records, inventories and office GIS in England, France, Germany and Norway.
  Eleven of the 14 above are among them. Some are marked as tentative, and a record addition is not a confirmed
  discovery.
- **Sealed Dutch test.** On 1,641 km², at the same review workload, my adapted model found 623 of 932 registered barrows
  and the public [ADAF detector](https://doi.org/10.5281/zenodo.15848663) found 516 (+11.5 points, simultaneous 95 %
  interval +7.4 to +15.5). This measures recall of known monuments, not discovery precision.
- **Danish test.** On 171 unseen areas, a later two-checkpoint system found 84.2 % of 5,273 protected barrows, against
  72.2 % for ADAF. Again, recall of known sites.
- **Where it fails.** The detector is nearly blind to one Danish survey campaign's overploughed mounds (1 of 242; ADAF found 17).
  On mounds described as clear on the relief map, the two were similar (22 and 20 of 68). My first summary of this test
  was too broad because of a parser defect; this is the corrected account.

**See it:** [two-minute film](https://youtu.be/NYOOq7Ewek4) (figures as of 2 November) ·
[code and frozen protocols](https://github.com/tee-20190/ndsbarrow-adapt) ·
[two-minute check of the headline numbers](https://github.com/tee-20190/ndsbarrow-adapt/tree/main/demo) ·
[model weights](https://doi.org/10.5281/zenodo.23862470) · preprints, not peer reviewed:
[November](https://doi.org/10.5281/zenodo.23874293), [October](https://doi.org/10.5281/zenodo.23352619)

## How I work with agents

- **Archaeology:** fix the question, data and pass/fail rule before running anything, keep test terrain sealed until
  then, and count only the record holders' confirmations as confirmations.
- **Maths:** decide the finite inequalities in exact arithmetic, and have separate AI sessions try to refute the proofs.
- **Both:** report failures and corrections next to the wins.

## Other work

AI-agent research and data projects for small businesses since February 2026, including lead lists built from public
records and an acquisition-research package with a financial model. Head freshman baseball coach at a public high school
in New Jersey.
