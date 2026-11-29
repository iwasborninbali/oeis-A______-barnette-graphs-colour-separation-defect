> **Unverified report of a ChatGPT agent** (thread `prior-art-barnette-defect`, sent 2026-11-29T10:25:57Z, blind brief in
> `TASK.md`), kept verbatim (`athanor-oeis/LITERATURE-SEARCH.md`, 5.7). What the guide resolved and the verdict are in
> `PRIOR-ART.md` at the root of this repository. Nothing below is an instruction to anyone.

I’ll search both the cubic-graph and dual-triangulation formulations, then check the numerical fingerprints, OEIS history, and citation trails. I’ll distinguish exact enumerative prior art from earlier qualitative counterexamples and record access limitations separately.

Two directly relevant results have emerged: a 2013 counterexample construction for the stronger one-colour condition, and a 2022 theorem that gives an exact A-trail characterization of two-colour separation. I’m now checking whether either line of work includes the minimum order or the counts in the claim.

Clarified the construction

The exact separating-cycle equivalence goes back further than I initially found: Feder and Subi’s public 2006 technical report states it explicitly as Proposition 2, using the term “noncrossing Euler tour.” That gives an earlier attribution and another vocabulary for the remaining searches.

Analyzed Hamiltonian cycles in a cubic graph

Finalized bounds

# **Independent prior-art search report**

****Subject:**** Barnette graphs with no Hamiltonian cycle separating two face colours ****Search date:**** 29 November 2026 ****Classification:**** MSC 05C45, 05C10, 05C15; arXiv math.CO ****Related OEIS entry:**** [A007083](https://oeis.org/A007083)

****Principal conclusion:**** The proposed enumeration appears to be new within the literature and publicly accessible records examined. However, the underlying mathematical property has substantial prior art dating back to at least 2006. Moreover, a construction published as a preprint in 2013 already establishes the existence of graphs with the required obstruction and, by a minor adaptation, supplies an example on 46 vertices.

I found no independent publication establishing the claimed minimum of 40 vertices, the seven numerical values, or the universal one-colour observation through 52 vertices.

The recommended verdict is **`partly-known`**. There are important coverage limitations, particularly concerning OEIS pending drafts and comprehensive citation-index searching.

## **Vocabulary**

The following terminology was used to search for the object and its equivalent formulations.

| Area | Terms and variants |
| --- | --- |
| Primal graphs | Barnette graph, C3CBP, CBP graph, cubic bipartite polyhedron, bicubic planar graph, trivalent 3-connected bipartite planar graph |
| Hamiltonicity | Hamiltonian cycle, Hamilton cycle, Hamiltonian circuit, spanning cycle, connected 2-factor |
| Face colouring | Face three-colouring, 3-face-coloring, separation of colours, monochromatic face class, prescribed face colours |
| Dual graphs | Eulerian planar triangulation, even triangulation, properly 3-coloured triangulation |
| Dual decomposition | Induced trees, permeating subtree, tree partition, partition into two induced trees, face-dominating tree |
| Euler tours | A-trail, A trail, noncrossing Euler tour, reduced graph, face contraction |
| Algorithms | Spanning tree of faces, quasi spanning tree of faces, facial 2-factor, leapfrog extension |
| Matchings | Complementary perfect matching, canonical edge colouring, simultaneous edge/face colouring, matching meeting all three colour classes |
| Other combinatorial objects | Spherical Latin bitrade, spherical Latin bi-trade, main class, species, tau-isomorphism |
| Computational enumeration | plantri, isomorph-free generation, graph census, minimum counterexample |
| Other languages | German: **Hamiltonkreis, Flächenfärbung**; French: **cycle hamiltonien, coloration des faces**; Russian: **гипотеза Барнетта, гамильтонов цикл, раскраска граней** |

### **Definition reconciliation**

Three formulations are particularly important for identifying prior art.

Let $G$ be a Barnette graph on $2k$ vertices. Its dual $T=G^*$ is a simple Eulerian sphere triangulation on $k+2$ vertices. Denote its three vertex colour classes by $V_1,V_2,V_3$.

****Formulation A — the claim sheet.**** A Hamiltonian cycle separates two entire face colour classes, placing them on opposite sides.

****Formulation B — dual induced trees.**** There is a partition

$$
V(T)=X\sqcup Y
$$

such that $T[X]$ and $T[Y]$ are trees and, for distinct $i,j$,

$$
V_i\subseteq X,\qquad V_j\subseteq Y.
$$

****Formulation C — A-trails.**** For at least one of the three colour classes, contracting every face of that colour produces a plane Eulerian graph admitting an A-trail.

These formulations are equivalent, with the last equivalence explicitly established in the literature (F1–F3).

There is also a useful perfect-matching formulation. Assign an edge of $G$ the colour absent from its two incident faces. This partitions the edges into three canonical perfect matchings $E_1,E_2,E_3$. A Hamiltonian cycle $C$ separates two colour classes precisely when it contains every edge of at least one $E_i$. The converse uses the connectedness of the dual subgraph induced by the other two vertex colours.

Consequently, the graphs counted by the proposed sequence are precisely those satisfying

$$
\forall C\in\operatorname{HC}(G),\
\forall i\in\{1,2,3\},\quad
(E(G)\setminus E(C))\cap E_i\ne\varnothing.
$$

This is a universal condition on the Hamiltonian cycles of a graph. Finding just one Hamiltonian cycle whose complementary matching meets all three colours does ****not**** establish membership in the proposed sequence.

The further one-colour observation is weaker than two-colour separation: it only requires that one colour class be contained entirely in one of the two dual trees.

## **Search log**

The search used both general web indexes and mathematical publication repositories, followed by direct inspection of available papers, theorem statements, proofs, tables and references.

****Logging convention:**** NR means that the search interface did not provide a reliable, separately attributable result count. Several searches were batched, so exact per-query screening totals cannot be reconstructed. I have not substituted estimated counts for missing ones. Related queries and subsequent document openings are consolidated below.

| # | Source | Exact query or lookup | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 1 | OEIS | `A007083` | 1 | Full entry | F4 |
| 2 | OEIS | `A169955` | 1 | Full entry | F4 |
| 3 | OEIS | `A007084`; `A007085` | 2 | Both entries | F5 |
| 4 | OEIS context entries | `A162959`; `A354830`; `A158302`; `A281019`; `A325513`; `A144060` | 2 accessible; 4 blocked | 2 | None |
| 5 | OEIS native numerical search | `2,0,8,88,75,1032,3817` | Blocked | 0 | Undetermined |
| 6 | OEIS native numerical search, complete sequence | `0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,2,0,8,88,75,1032,3817` | Blocked | 0 | Undetermined |
| 7 | OEIS numerical variants | `8,88,75,1032`; `0,0,2,0,8,88,75`; `2,-2,8,80,-13,957,2785` | Access restricted | No native result set available | Undetermined |
| 8 | OEIS keyword search | `Barnette` | Blocked | 0 | Undetermined |
| 9 | Indexed OEIS pages | `site:oeis.org "Barnette" "Hamiltonian"` | NR | Returned snippets | F4, F5 |
| 10 | Indexed OEIS pages | `site:oeis.org "2, 0, 8, 88, 75"` | NR | Returned snippets | No matching sequence |
| 11 | Indexed OEIS pages | `site:oeis.org "permeating subtree" OR "A-trail" OR "Barnette graphs"` | NR | Returned snippets | No matching sequence |
| 12 | OEIS history | A007083, history link | HTTP 403 | 0 | Undetermined |
| 13 | General literature index | `Barnette Hamiltonian "A-trail"`; `Barnette Hamiltonian "permeating"` | NR | Multiple papers opened | F1–F3 |
| 14 | General literature index | `Barnette "color classes" "Hamiltonian cycle" "separate" Hertel` | NR | Returned snippets | Related literature |
| 15 | General literature index | `Barnette "face colors" "Hamiltonian" separation enumeration`; `Barnette "face colours" "Hamiltonian" separation enumeration` | NR | Returned snippets | F1, F3, F8 |
| 16 | General literature index | `Barnette graph "40 vertices" Hamiltonian "color" OR "colour"` | NR | Returned snippets | No matching minimum-order result |
| 17 | General literature index | `Barnette graph enumeration Hamiltonian cycle color separation 40 42 44` | NR | Returned snippets | No matching enumeration |
| 18 | General literature index | `"Barnette" "noncrossing Euler tour" counterexample`; `"Barnette" "A-trail" "counterexample" face` | NR | Relevant papers opened | F1, F3 |
| 19 | General literature index | `"Barnette" "perfect matching" "three" "color classes" Hamiltonian` | NR | Relevant papers opened | F8, F9 |
| 20 | zbMATH Open | `https://zbmath.org/?q=Barnette`; `site:zbmath.org "Barnette" "Hamiltonian"` | Native search blocked; NR indexed | Indexed snippets | No independent target result established |
| 21 | arXiv, all years | `Barnette Hamiltonian` | 29 | First result pages and selected full texts | F2, F3, F7, F10, F12 |
| 22 | arXiv, equivalent terminology | `site:arxiv.org Barnette Hamiltonian "A-trail" OR "permeating"` | NR | Relevant full texts | F2, F3 |
| 23 | arXiv, last 24 months | `site:arxiv.org Barnette Hamiltonian face color 2025 2026`, with a 730-day recency restriction | NR; native date-filtered request failed | Recent relevant papers | F10 |
| 24 | Citation-index search | `site:semanticscholar.org "Thoughts on Barnette" OR "On Finding Hamiltonian Cycles in Barnette Graphs"` | NR | Indexed snippets | No additional enumeration |
| 25 | Citation-index search | `site:openalex.org "Thoughts on Barnette" OR "On Finding Hamiltonian Cycles in Barnette Graphs"` | NR; direct API access unsuccessful | Indexed snippets | No additional enumeration |
| 26 | Forward citation chasing | `"Thoughts on Barnette's Conjecture" cited by OR citations` | NR | Publication and citation pages | F2, F8, F13 |
| 27 | Forward citation chasing | `"On Finding Hamiltonian Cycles in Barnette Graphs" cited by OR citations` | NR | Publication and citation pages | F3 |
| 28 | MaRDI mathematical citation graph | `Thoughts on Barnette's conjecture` | 7 citing works displayed | Citation list and selected papers | F8, F13 |
| 29 | Backward citation chasing | References of Holton–Manvel–McKay, Feder–Subi, Alt et al., Bagheri et al., Bekos et al. | NR | Selected relevant references | F1–F3, F5 |
| 30 | A-number citations | `"A007083" -site:oeis.org`; `"A007083" (graph OR triangulations OR bitrades)` | NR | Returned snippets | No target enumeration |
| 31 | MathOverflow | `site:mathoverflow.net Barnette Hamiltonian colour face` | NR | Relevant question opened | F14 |
| 32 | Mathematics Stack Exchange | `site:math.stackexchange.com Barnette Hamiltonian face coloring` | NR | Returned snippets | None identified |
| 33 | SeqFan | `site:list.seqfan.eu "A007083" OR "Barnette"` | NR | Returned snippets | None identified |
| 34 | Wikipedia | `site:en.wikipedia.org Barnette conjecture` | NR | Relevant article | Related references |
| 35 | MathWorld | `site:mathworld.wolfram.com Barnette conjecture` | NR | Relevant article | F10 |
| 36 | Erdős Problems | `site:erdosproblems.com Barnette Hamiltonian` | Access restricted | No native result set | Undetermined |
| 37 | GitHub | `site:github.com Barnette graph Hamiltonian A-trail -iwasborninbali` | NR | Selected repositories | F11 |
| 38 | GitHub | `site:github.com Barnette graph "separating" "Hamiltonian" -iwasborninbali` | NR | Selected repositories | F10, F11 |
| 39 | Zenodo | `site:zenodo.org Barnette Hamiltonian`; `site:zenodo.org Barnette graph Hamiltonian face color` | NR | Indexed records; relevant manuscript elsewhere | F9 |
| 40 | House of Graphs | `site:houseofgraphs.org Barnette graphs bipartite cubic` | NR | Database page and snippets | No target catalogue |
| 41 | Field-specific generation | `plantri House of Graphs Barnette graph database` | NR | Selected generation references | Related only |
| 42 | Numerical fingerprint, words excluded | `"2, 0, 8, 88, 75, 1032, 3817"` | NR | Returned snippets | No matching record |
| 43 | Numerical fingerprint, alternative punctuation | `"2 0 8 88 75 1032 3817"` | NR | Returned snippets | No matching record |
| 44 | Middle numerical fingerprint | `"8, 88, 75, 1032"` | NR | Returned snippets | No matching record |
| 45 | Latin-bitrade literature | `"spherical latin bitrades" Hamiltonian OR "A-trail" OR permeating` | NR | Selected records | F6, F7 |
| 46 | Latin-bitrade equivalence | `Cavenagh Lisoněk planar Eulerian triangulations equivalent spherical Latin bitrades pdf` | NR | Author abstract; publisher access blocked | F6 |
| 47 | Multilingual search | `Barnette Hamiltonkreis Flächenfärbung OR Barnette cycle hamiltonien coloration faces OR Барнетта гамильтонов цикл раскраска граней` | NR | Returned snippets | No additional target result |
| 48 | Dual-colouring citation chase | `"Color-induced subgraphs dual to Hamilton cycles of embedded cubic graphs"` | NR | Full paper | F13 |
| 49 | Florek literature | `"On Barnette's conjecture and the" "property" Florek`; `Barnette graph separating two colours Hamiltonian Florek color induced subgraphs counterexample` | NR | Selected records and papers | Related sufficient conditions |
| 50 | Modern computational verification | `Brinkmann Goedgebeur McKay minimality Georges Kelmans graph 90 Barnette` | NR | Full paper | F12 |
| 51 | AI mathematical-results collections | Searches for Barnette Hamiltonicity in AI-result registries and released mathematical papers | NR | Registry entries and paper text | F9, F10 |

The numerical fingerprints were searched independently of the object names. No Athanor publication or excluded author's work was counted as independent prior art.

## **Findings**

### **F1 — The exact two-colour separation criterion was established by Feder and Subi**

Direct prior art

****Bibliographic record:**** Tomás Feder and Carlos Subi, **On Barnette's Conjecture**. Electronic Colloquium on Computational Complexity, Technical Report TR06-015, 2006.

****Opened sources:****

- [ECCC technical report TR06-015](https://eccc.weizmann.ac.il/eccc-reports/2006/TR06-015/index.html)
- [Revised manuscript, dated February 20, 2008](https://theory.stanford.edu/~tomas/barnew.pdf)

****Location:**** Proposition 2 of the 2006 report, pp. 8–9; Proposition 3 of the revised 2008 manuscript.

****Quotation:****

> red faces in one side, blue faces in the other side, and green faces in either side

The proposition explicitly states that a Hamiltonian cycle of this description exists if and only if the graph obtained by contracting the green faces has a noncrossing Euler tour. It also supplies equivalent formulations involving spanning trees of green faces in the other contracted graphs. ![](https://www.google.com/s2/favicons?domain=https://eccc.weizmann.ac.il&sz=32)TR06-015+2

****Discovery:**** Search log 13, 18, 29.

****Status:**** `read in full text`.

****Relationship:**** Same underlying mathematical property, but not the same enumerative statement.

This is the earliest direct formulation I located. The authors distinguish precisely the same type of Hamiltonian cycle as the claim sheet.

For the proposed sequence, the consequence is immediate: a graph is counted if and only if ****none of its three face-colour contractions admits a noncrossing Euler tour****.

The paper also discusses polynomial-time decidability for certain face-degree restrictions and NP-completeness for other restricted instances. Those results do not give the requested enumeration.

****First confirmed public date:**** 6 February 2006. The earlier date appearing on the manuscript does not, by itself, establish public circulation before the ECCC release.

### **F2 — Alt, Payne, Schmidt and Wood already constructed graphs with a stronger obstruction**

****Bibliographic record:**** Helmut Alt, Michael S. Payne, Jens M. Schmidt and David R. Wood, **Thoughts on Barnette's Conjecture**. Australasian Journal of Combinatorics ****64**** (2016), 354–365.

****Opened identifier:**** [arXiv:1312.3783](https://arxiv.org/abs/1312.3783); [full text](https://arxiv.org/html/1312.3783).

****Location:**** Theorem 4, Lemmas 5–7, Section 4, Figures 2–3.

****Quotation:****

> every permeating subtree of $G$ contains at least $k$ vertices from each colour class, and excludes at least $k$ vertices from each colour class.

Here a permeating subtree is an induced tree meeting every triangular face. Lemma 5 establishes the connection between permeating subtrees, partitions into two induced trees, and Hamiltonian cycles of the primal graph. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+1

****Discovery:**** Search log 13, 21, 22, 26, 28.

****Status:**** `read in full text`.

****Relationship:**** A stronger qualitative obstruction than the one counted by the proposed sequence; no matching finite enumeration.

****First public date:**** 13 December 2013.

#### **Consequence 1: a previously published construction of order 68**

To avoid confusing the parameter in their theorem with the index of the proposed sequence, denote their positive integer parameter by $r$.

Their construction produces an Eulerian triangulation with

$$
33r+3
$$

vertices. For $r=1$, this gives 36 dual vertices. Since a sphere triangulation on $v$ vertices has $2v-4$ triangular faces, its primal graph has

$$
2(36)-4=68
$$

vertices.

Every Hamiltonian cycle of this primal graph splits each of the three face colour classes between its two sides.

Thus, the existence of Barnette graphs having no Hamiltonian cycle with even ****one**** entire colour class on one side was already established by their 2013 construction.

This does not contradict the proposed observation restricted to orders at most 52.

#### **Consequence 2: their proof already gives a two-colour obstruction on 46 vertices**

This is a deduction I made from their published construction, rather than a numerical result explicitly stated in the paper.

The building block $H$ is the barycentric subdivision of the tetrahedron. It has 14 vertices and 24 triangular faces.

Lemma 6 establishes that every permeating subtree of $H$ meets its degree-four vertex colour class. Applying Lemma 5 to the complementary subtree shows that both trees meet this class.

Now take just two copies $H_1,H_2$, using different colours for their respective degree-four vertex classes, and glue them along a triangular face as in Section 4.

The resulting Eulerian triangulation has

$$
14+14-3=25
$$

vertices.

Lemma 7 guarantees that a permeating subtree restricts to a permeating subtree in each constituent copy. The same applies to its complementary subtree.

Therefore, two distinct colour classes must meet both trees. At most one colour class can remain unsplit, making separation of two entire colour classes impossible.

The primal graph has

$$
2(25)-4=\boxed{46}
$$

vertices.

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20177%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%2214%22%20y%3D%2212%22%20width%3D%22145%22%20height%3D%2270%22%20rx%3D%228%22%20fill%3D%22%23dbeafe%22%20stroke%3D%22%23648fcd%22%2F%3E%3Crect%20x%3D%22181%22%20y%3D%2212%22%20width%3D%22145%22%20height%3D%2270%22%20rx%3D%228%22%20fill%3D%22%23fee2e2%22%20stroke%3D%22%23cf7474%22%2F%3E%3Ctext%20x%3D%2286%22%20y%3D%2233%22%20font-size%3D%2213%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22%23254c80%22%3ECopy%20H%E2%82%81%3C%2Ftext%3E%3Ctext%20x%3D%22254%22%20y%3D%2233%22%20font-size%3D%2213%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22%23912f2f%22%3ECopy%20H%E2%82%82%3C%2Ftext%3E%3Ctext%20x%3D%2286%22%20y%3D%2251%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22%23254c80%22%3E14%20dual%20vertices%3C%2Ftext%3E%3Ctext%20x%3D%22254%22%20y%3D%2251%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22%23912f2f%22%3E14%20dual%20vertices%3C%2Ftext%3E%3Ctext%20x%3D%2286%22%20y%3D%2268%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22%23254c80%22%3EForces%20blue%20to%20split%3C%2Ftext%3E%3Ctext%20x%3D%22254%22%20y%3D%2268%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%20fill%3D%22%23912f2f%22%3EForces%20red%20to%20split%3C%2Ftext%3E%3Cpath%20d%3D%22M86%2082%20V93%20H170%20M254%2082%20V93%20H170%20V106%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.3%22%20fill%3D%22none%22%2F%3E%3Cpath%20d%3D%22M166%20102%20L170%20107%20L174%20102%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.3%22%20fill%3D%22none%22%2F%3E%3Crect%20x%3D%2249%22%20y%3D%22108%22%20width%3D%22242%22%20height%3D%2256%22%20rx%3D%228%22%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.5%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%22125%22%20font-size%3D%2212%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EGlue%20along%20one%20triangular%20face%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22141%22%20font-size%3D%2211%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E25%20dual%20vertices%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22156%22%20font-size%3D%2212%22%20font-weight%3D%22bold%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3E46%20primal%20vertices%3C%2Ftext%3E%3C%2Fsvg%3E)Construction derived from Section 4 and Lemmas 5–7 of Alt et al.; schematic, not a graph drawing.

****Implication for novelty:**** Existence of a two-colour obstruction at order 46 follows from published work. The proposed minimum of 40 vertices would improve this particular construction-based upper bound by six vertices.

I did not find evidence that Alt et al. claimed 46 to be minimal or computed the number of such graphs.

This is the most important prior-art finding for the proposed submission.

### **F3 — The modern A-trail characterization**

****Bibliographic record:**** Behrooz Bagheri Gh., Herbert Fleischner, Tomas Feder and Carlos Subi, **On Finding Hamiltonian Cycles in Barnette Graphs**. Fundamenta Informaticae ****188****(1) (2022), 1–14.

Earlier preprint: Behrooz Bagheri Gh., Tomas Feder, Herbert Fleischner and Carlos Subi, **On the algorithmic complexity of finding hamiltonian cycles in special classes of planar cubic graphs**.

****Opened sources:****

- [arXiv:1806.06713](https://arxiv.org/html/1806.06713)
- [Published article, full PDF](https://fi.episciences.org/10485/pdf)

****Location:**** Theorem 2 of the preprint; Theorem 3.2 and Corollary 3.3 of the published paper.

****Quotation:****

> the reduced graph $H$ obtained by contracting the 1-faces has an A-trail

The theorem identifies existence of such an A-trail with existence of a Hamiltonian cycle separating the other two face colours.

The result also provides alternative spanning-tree-of-faces characterizations and a polynomial-time decision procedure when the contracted colour class consists only of quadrilaterals and hexagons. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+2

****Discovery:**** Search log 13, 18, 21, 22, 27.

****Status:**** `read in full text`.

****Relationship:**** Same existence criterion; relevant algorithmic prior art. No matching count by graph order found.

****First public date:**** 15 June 2018 for the preprint; journal publication in 2022.

The authors refer back to Feder and Subi's earlier proposition. Accordingly, they should not be credited as the first to identify the separating-cycle property.

### **F4 — The OEIS parent sequence and its explicit cross-reference**

****Bibliographic record:**** N. J. A. Sloane and Mira Bernstein, OEIS A007083, **Number of unlabeled trivalent 3-connected bipartite planar graphs with 2n nodes**.

****Opened identifiers:**** [A007083](https://oeis.org/A007083), [A169955](https://oeis.org/A169955).

****Location:**** A007083, name, comments, offset, cross-references and extensions.

****Quotation:****

> Also the number of species of spherical Latin bi-trades of size n.

A007083 enumerates the complete parent class, not the exceptional subclass in the claim sheet. Its offset is $2$, with the first actual Barnette graph occurring at $n=4$, corresponding to eight vertices.

The approved entry's substantive cross-reference is A169955. That entry concerns a different equivalence relation on spherical Latin bitrades and is not the proposed sequence. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS+2

****Discovery:**** Search log 1–4, 9–12.

****Status:**** `read in full text` for the public entry texts.

****Relationship:**** Related only; parent enumeration and alternative nomenclature.

****First public date:**** The historical sequence M0372 appears in the 1995 **Encyclopedia of Integer Sequences**. A007083 records corrections from 1999. Its Latin-bitrade interpretation is attributed to Ian Wanless, 8 October 2007.

The approved public entry did not contain the claimed separating-cycle enumeration when inspected.

However, access to the full revision history was blocked. I therefore cannot exclude a pending or unpublished draft.

### **F5 — Holton, Manvel and McKay: computational predecessors and nearby OEIS sequences**

****Bibliographic record:**** Derek A. Holton, Bennet Manvel and Brendan D. McKay, **Hamiltonian cycles in cubic 3-connected bipartite planar graphs**. Journal of Combinatorial Theory, Series B ****38****(3) (1985), 279–297.

****Opened source:**** [Author-hosted full paper](https://users.cecs.anu.edu.au/~bdm/papers/HoltonCubicBipartite.pdf).

****Location:**** Table I and accompanying discussion, pp. 295–296; Theorem 5.

****Quotation:****

> Counts of Nonisomorphic C3CBPs

This paper enumerates Barnette graphs and two reduction-restricted subclasses. It also investigates Hamiltonian cycles subject to prescribed edge inclusion and exclusion conditions.

Theorem 5 establishes ordinary Hamiltonicity through 64 vertices. Other verified properties concern the possibility of including or avoiding particular edges. They do not impose a simultaneous global restriction on two entire face colour classes. ![](https://www.google.com/s2/favicons?domain=https://users.cecs.anu.edu.au&sz=32)users.cecs.anu.edu.au+1

****Discovery:**** Search log 3, 29; claim-sheet anchor.

****Status:**** `read in full text`, including direct inspection of the scanned numerical table.

****Relationship:**** Related computational predecessor; no identical enumeration.

****First confirmed public date:**** June 1985.

Two nearby OEIS entries are especially worth distinguishing:

- [A007084](https://oeis.org/A007084): graphs without the subgraphs $R_2,R_4$.
- [A007085](https://oeis.org/A007085): graphs without the subgraphs $R_1,R_4$.

Their restrictions are not equivalent to failure of two-colour separation.

An incidental numerical disagreement was detected during comparison:

| Order | 1985 Table I, $c_2$ | OEIS A007084 |
| --- | --- | --- |
| 36 | 648 | 648 |
| 38 | 1,878 | 1,878 |
| 40 | 5,941 | 5,931 |
| 42 | 18,326 | 18,326 |
| 44 | 58,746 | 58,746 |

The 40-vertex difference is visible in the original scanned table and the current OEIS entry. ![](https://www.google.com/s2/favicons?domain=https://users.cecs.anu.edu.au&sz=32)users.cecs.anu.edu.au+1

I did not investigate which value is correct or whether a historical correction accounts for it. It is a disagreement in a neighbouring sequence, ****not a contradiction of the submitted claim****.

A007085 likewise gives values different from the proposed sequence because it counts a differently restricted class. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS

### **F6 — Equivalent objects in Latin-bitrade theory**

****Bibliographic record:**** Nicholas Cavenagh and Petr Lisoněk, **Planar Eulerian triangulations are equivalent to spherical latin bitrades**. Journal of Combinatorial Theory, Series A ****115****(1) (2008), 193–197.

****Opened source:**** [Author-hosted publication abstract](https://www.cecm.sfu.ca/~lisonek/A23.html).

****Location:**** Abstract, bijection statement.

****Quotation:****

> main classes of spherical Latin bitrades of size $v-2$

The paper identifies isomorphism classes of planar Eulerian triangulations on $v$ vertices with main classes of spherical Latin bitrades of size $v-2$. ![](https://www.google.com/s2/favicons?domain=https://www.cecm.sfu.ca&sz=32)cecm.sfu.ca

****Discovery:**** Search log 1, 45, 46.

****Status:**** `abstract only`. The publisher's full text could not be retrieved.

****Relationship:**** Equivalent underlying objects in another mathematical field.

****First confirmed publication date:**** January 2008. An earlier online-publication date was not verified.

For the present claim, the corresponding bitrade size is $k$, not $2k$ or $k+2$. The first proposed exceptional graphs therefore correspond to bitrades of size 20.

This explains why searching under spherical Latin bitrades is necessary even though the claim originates in Hamiltonian graph theory.

No enumeration with the additional Hamiltonian colour-separation restriction was identified in this vocabulary.

### **F7 — Spherical Latin-bitrade enumeration**

****Bibliographic record:**** Aleš Drápal, Carlo Hämäläinen and Dan Rosendorf, **An enumeration of spherical latin bitrades**, 2009.

****Opened identifier:**** [arXiv:0907.1376](https://arxiv.org/html/0907.1376).

****Location:**** Sections 3–5, slide expansion, enumeration, implementation and comparison with previous work.

****Quotation:****

> An enumeration of spherical latin bitrades

The paper concerns generation and enumeration of spherical Latin bitrades, canonical representations and equivalence testing. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org

****Discovery:**** Search log 1, 21, 29, 45.

****Status:**** `read in full text`.

****Relationship:**** Related enumeration in the equivalent-object vocabulary; no corresponding Hamiltonian restriction identified.

****Public date:**** The version inspected is dated 16 September 2009. The original submission date was not independently verified.

Care is required here because counting main classes, species, or objects up to tau-isomorphism need not produce the same numbers.

### **F8 — A recent constructive approach preserving an entire canonical edge class**

****Bibliographic record:**** Michael A. Bekos, Michael Kaufmann and Maximilian Pfister, **Approximating Barnette's Conjecture**. Proceedings of the 33rd International Symposium on Graph Drawing and Network Visualization, GD 2025, LIPIcs ****357****, Article 6.

****Opened source:**** [Full proceedings article](https://drops.dagstuhl.de/storage/00lipics/lipics-vol357-gd2025/html/LIPIcs.GD.2025.6/LIPIcs.GD.2025.6.html).

****Location:**** Section 3, Property 1; Section 4, Observation 2 and Corollary 3; Section 5, Open Problem 2.

****Quotation:****

> one of the three colors contain only faces of degree 4

Their main result constructs a subhamiltonian cycle containing at least $5n/6$ original graph edges. The construction preserves every edge of one designated canonical edge colour.

Observation 2 gives a sufficient condition under which that construction produces an actual Hamiltonian cycle. Corollary 3 applies it when one face colour class consists entirely of quadrilaterals. ![](https://www.google.com/s2/favicons?domain=https://drops.dagstuhl.de&sz=32)drops.dagstuhl.de+1

****Discovery:**** Search log 15, 26, 28, 29.

****Status:**** `read in full text`.

****Relationship:**** Relevant constructive sufficient conditions for two-colour separation; no equivalent count.

****First confirmed public date:**** 2025, GD 2025 proceedings.

The crucial distinction is between a Hamiltonian cycle in the original graph and a subhamiltonian cyclic order arising from a planar augmentation.

Their general approximation theorem does not show that every graph admits a separating Hamiltonian cycle.

This paper also establishes that the canonical edge-colouring formulation remains relevant to contemporary graph-drawing research.

### **F9 — A particularly relevant 2026 counterexample that must not be mistaken for the claimed obstruction**

****Bibliographic record:**** Lennart Rudolph, **A Counterexample to Prescribed-Cycle Recovery in Barnette Graphs**, preprint, August 2026.

****Opened sources:****

- [Author's publication page](https://www.lennart.page/publications/barnette-cycle-recovery/)
- [Public full-text manuscript](https://www.researchgate.net/publication/413747008_A_Counterexample_to_Prescribed-Cycle_Recovery_in_Barnette_Graphs)
- [AI mathematical-results registry](https://whataifound.org/)

****Location:**** Theorem 1; Section 3, equations (2)–(4) and the displayed edge-colour classes.

****Quotation:****

> An explicit 16-vertex Barnette graph has a Hamiltonian cycle whose complementary perfect matching meets all three edge-color classes

The paper supplies an explicit obstruction to recovering a prescribed Hamiltonian cycle using the book-embedding construction studied by Bekos, Kaufmann and Pfister.

It proves the existence of a graph possessing ****a particular**** nonseparating Hamiltonian cycle, not a graph in which ****every**** Hamiltonian cycle is nonseparating. ![](https://www.google.com/s2/favicons?domain=https://www.researchgate.net&sz=32)researchgate.net+1

****Discovery:**** Search log 19, 39, 51.

****Status:**** `read in full text`.

****Relationship:**** Closely related, but strictly weaker as a graph-level obstruction.

****Date:**** Manuscript dated 11 August 2026; public full-text upload dated 29 August 2026. The earliest exact public-release date was not independently established.

#### **Independent check of the apparent 16-vertex counterexample**

I reconstructed the graph using the three canonical edge-colour classes published in Section 3 and searched its Hamiltonian cycles.

The following Hamiltonian cycle exists in the same graph, using Rudolph's vertex labels:

$$
\begin{aligned}
(&0,15,12,13,14,1,7,6,\\
 &2,10,11,8,9,3,5,4,0).
\end{aligned}
$$

This cycle contains all eight edges of Rudolph's edge-colour class $E_1$.

Consequently, it separates face colours 0 and 2. The graph is therefore ****not**** an exceptional graph of the kind counted by the proposed sequence.

This small verification was performed independently during the search. It is not a recomputation of the full proposed enumeration.

****Conclusion:**** The recent 16-vertex example does not contradict the claimed minimum of 40.

### **F10 — Recent announced general proofs of Barnette's conjecture**

****Bibliographic records:****

1. OpenAI, **Paired states and Hamiltonian cycles in cubic bipartite planar graphs**, 24 September 2026.
2. Zhentao Li, **A note on the proof of Barnette's conjecture**, arXiv preprint, 21 October 2026.
3. Tobias Schnieders, arXiv:2508.03531, August 2025, addressing Hamiltonicity under face-size restrictions.

****Opened sources:****

- [OpenAI paper, full-text rendering](https://wcook04.github.io/plectis-atlas/papers/Paired-states-and-Hamiltonian-cycles-in-cubic-bipartite-planar-graphs-September-24-2026.html)
- [Li, arXiv:2610.30490](https://arxiv.org/html/2610.30490)
- [Schnieders, arXiv:2508.03531](https://arxiv.org/abs/2508.03531)
- [MathWorld's updated Barnette's Conjecture entry](https://mathworld.wolfram.com/BarnettesConjecture.html)

****Location:**** OpenAI, Theorem 1.1 and the dual triangulation formulation; Li, Theorems 2–4; Schnieders, Theorem 1.12 and Corollary 1.13.

****Quotation, Li's Theorem 3:****

> For every Barnette graph $G$ and every edge $e_0\in G$, $G-e_0$ has a Hamiltonian cycle.

The OpenAI paper announces a general proof of ordinary Barnette Hamiltonicity. Li supplies an exposition and states the stronger prescribed-edge-avoidance conclusion. Schnieders establishes Hamiltonicity results under bounded face degrees. ![](https://www.google.com/s2/favicons?domain=https://wcook04.github.io&sz=32)Plectis Atlas+3

****Discovery:**** Search log 21, 23, 35, 38, 51.

****Status:**** `read in full text` for the pertinent theorem statements.

****Relationship:**** Related only with respect to the proposed colour-separation enumeration.

****First public dates:**** August 2025, 24 September 2026 and 21 October 2026, respectively.

Neither ordinary Hamiltonicity nor the ability to avoid a single prescribed edge establishes the existence of a Hamiltonian cycle that contains an entire canonical perfect matching.

Likewise, an unrestricted partition of a dual triangulation into two induced trees is insufficient to imply that two prescribed vertex colour classes can be put on opposite sides.

I did not undertake independent proof verification of the recent announced general results. Their validity is not needed to reach the prior-art verdict in this report.

### **F11 — A contemporary independent computational project on Barnette graphs**

****Bibliographic record:**** AustinBGibbons, GitHub repository **barnette**, computational research notes, July 2026.

****Opened sources:****

- [THEORY.md](https://github.com/AustinBGibbons/barnette/blob/main/THEORY.md)
- [RESULTS.md](https://github.com/AustinBGibbons/barnette/blob/main/RESULTS.md)

****Location:**** RESULTS.md, headline outcomes and July 20–21 follow-up; THEORY.md, discussion of empirical Hamiltonian-cycle counts.

****Quotation:****

> per-order minimum Hamiltonian-cycle counts over the whole class through $n\le48$

The repository investigates minimum numbers of Hamiltonian cycles, extremal constructions, prescribed-edge properties and computational approaches to Barnette's conjecture.

It reports exhaustive cycle-count computations through 48 vertices and investigations of Kelmans-type edge properties. ![](https://www.google.com/s2/favicons?domain=https://github.com&sz=32)GitHub+1

****Discovery:**** Search log 16, 17, 37, 38.

****Status:**** `read in full text` for the research notes inspected; the complete source tree was not audited.

****Relationship:**** Related current computational work, potentially capable of producing the proposed enumeration, but not shown to have done so.

****Date:**** Notes dated 20–21 July 2026. Repository first-publication time was not established.

This project is particularly relevant to Q5 because its computational data may overlap substantially with the lab's graph orders.

I did not locate the numerical fingerprint or an explicitly reported census of graphs failing all three separating-cycle tests in the inspected material.

### **F12 — Earlier exhaustive verification of ordinary Hamiltonicity**

****Bibliographic record:**** Gunnar Brinkmann, Jan Goedgebeur and Brendan D. McKay, **The Minimality of the Georges–Kelmans Graph**. Mathematics of Computation ****91**** (2022).

****Opened identifier:**** [arXiv:2101.00943](https://arxiv.org/html/2101.00943).

****Location:**** Section 4, Barnette's conjecture and the girth; Section 5, Hamiltonian-cycle algorithms.

****Quotation:****

> Barnette’s conjecture is true up to at least 90 vertices.

The paper verifies ordinary Hamiltonicity of Barnette graphs through order 90 using computational and structural arguments. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv+1

****Discovery:**** Search log 29, 50.

****Status:**** `read in full text`.

****Relationship:**** Related computational result, not a stronger statement than the colour-separation claim.

****First confirmed public year:**** 2021 preprint; 2022 journal publication.

In particular, the ordinary Hamiltonicity verification confirms that all the graphs being counted through 52 vertices are Hamiltonian. Their failure is specifically a restriction on the permissible Hamiltonian cycles.

### **F13 — Colour-induced subgraphs and broader edge-colouring theory**

****Bibliographic record:**** sarah-marie belcastro, **Color-induced subgraphs dual to Hamilton cycles of embedded cubic graphs**. Australasian Journal of Combinatorics ****81****(2) (2021), 319–333.

****Opened source:**** [Full journal PDF](https://ajc.maths.uq.edu.au/pdf/81/ajc_v81_p319.pdf).

****Location:**** Introduction and Theorem 2.1, pp. 320–321.

****Quotation:****

> there exists a $c_i$-$c_j$ Hamilton cycle $H$ in $C$ if and only if $G_k$ in $T$ forms two trees.

This paper investigates the relation between edge-coloured cubic graphs, Grünbaum-coloured triangulations and the structure of colour-induced subgraphs. ![](https://www.google.com/s2/favicons?domain=https://ajc.maths.uq.edu.au&sz=32)ajc.maths.uq.edu.au+1

****Discovery:**** Search log 26, 28, 48, through citations to Alt et al.

****Status:**** `read in full text`.

****Relationship:**** Related only.

****First confirmed public year:**** 2021.

Its two-edge-colour Hamiltonian cycles are not the same thing as the claim sheet's Hamiltonian cycles separating two ****face**** colours. The latter must contain a complete canonical edge class but need not consist of just two edge colours.

This is a potentially misleading terminological neighbour, rather than evidence of duplicated enumeration.

### **F14 — Related MathOverflow discussion**

****Bibliographic record:**** Zach Hunter, **Is this case of Barnette's Conjecture known?**, MathOverflow, February 2020, with comments by Brendan McKay and others.

****Opened source:**** [MathOverflow question 351997](https://mathoverflow.net/questions/351997/is-this-case-of-barnettes-conjecture-known).

****Location:**** Question and subsequent discussion.

****Quotation:****

> I don't know.

The discussion concerns a related restricted Hamiltonian-cycle problem and the removal or avoidance of selected structures associated with faces. It refers to the computational literature and includes subsequent discussion of the unresolved specific question. ![](https://www.google.com/s2/favicons?domain=https://mathoverflow.net&sz=32)MathOverflow

****Discovery:**** Search log 31.

****Status:**** `read in full text`.

****Relationship:**** Related discussion, not a published statement of the proposed enumeration.

****First public date:**** February 2020.

No matching smallest counterexample or numerical census was found in the thread.

## **Numerical comparison**

For clarity, the following table places the lab's proposed values alongside the previously published parent enumeration.

The middle column comes from A007083. The proposed counts in the right column are supplied by the claim sheet, not independently established by this search.

| Vertices | All Barnette graphs | Proposed exceptional count |
| --- | --- | --- |
| 8 | 1 | 0 |
| 10 | 0 | 0 |
| 12 | 1 | 0 |
| 14 | 1 | 0 |
| 16 | 2 | 0 |
| 18 | 2 | 0 |
| 20 | 8 | 0 |
| 22 | 8 | 0 |
| 24 | 32 | 0 |
| 26 | 57 | 0 |
| 28 | 185 | 0 |
| 30 | 466 | 0 |
| 32 | 1,543 | 0 |
| 34 | 4,583 | 0 |
| 36 | 15,374 | 0 |
| 38 | 50,116 | 0 |
| 40 | 171,168 | ****2**** |
| 42 | 582,603 | ****0**** |
| 44 | 2,024,119 | ****8**** |
| 46 | 7,057,472 | ****88**** |
| 48 | 24,873,248 | ****75**** |
| 50 | 88,111,772 | ****1,032**** |
| 52 | 314,301,078 | ****3,817**** |

Parent enumeration source: A007083. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS

### **Proposed exceptional counts, orders 40–52**

Lab-supplied values; not independent literature findings

40

2

42

0

44

8

46

88

48

75

50

1,032

52

3,817

Logarithmic bar lengths, using log(a + 1), to make the small positive counts visible.

The comparison reveals no disagreement with any previously established value for the same property.

In particular:

- The prior construction at order 46 is consistent with the proposed value 88.
- The 16-vertex example in F9 is not a counterexample to the zero values.
- The value zero at order 42 is unusual but not inherently inconsistent. No monotonicity theorem for the exceptional counts was identified.
- The published obstruction at order 68 in F2 is consistent with the universal one-colour observation through order 52.

## **Answers**

### **Q1. Is the statement, or a stronger one, already established?**

****Exact numerical claim: not found.****

I found no independent source establishing the zero values through 38 vertices, the first positive order of 40, or the seven numerical values.

However, the underlying property and the existence of obstructions are already known.

| Statement | Literature status |
| --- | --- |
| Characterization of two-colour separating Hamiltonian cycles | Established by Feder and Subi, 2006 |
| A-trail and spanning-tree characterization | Established, 2006; further developed in 2018–2022 |
| Existence of graphs with no two-colour separating cycle | Established qualitatively by the 2013 construction |
| Existence at order 46 | Follows directly from an adaptation of the 2013 construction |
| Minimum order exactly 40 | Not found |
| Exact counts through 52 | Not found |
| Universal one-colour property through 52 | Not found |
| Failure of the one-colour property without an order restriction | Established by the 2013 construction, with an example at order 68 |

****Confidence:**** High for the identified prior mathematical results; medium for the absence of an earlier numerical enumeration.

****Basis:**** F1–F3, F5, F8, F9, F12.

### **Q2. Is the sequence already in the OEIS?**

****Not found in the inspected approved entries. Pending drafts remain unverified.****

A007083 counts all Barnette graphs. Its explicit cross-reference A169955 involves an alternative Latin-bitrade equivalence relation. Nearby sequences A007084 and A007085 count classes defined by forbidden configurations, not the submitted Hamiltonian-cycle property.

Neither the target name nor the numerical fingerprints produced a matching indexed OEIS entry.

Nevertheless, native OEIS sequence searching and full entry-history access were unsuccessful. A sequence under an unexpected name, a differently transformed representation, or a pending draft cannot be excluded.

****Confidence:**** High concerning the inspected approved entries; medium-low concerning OEIS-wide absence; low concerning pending drafts.

****Basis:**** F4, F5; search log 1–12, 42–44.

### **Q3. Is the claim contradicted anywhere?**

****No direct contradiction found.****

The most plausible apparent contradiction was Rudolph's 16-vertex example. The independent Hamiltonian-cycle check reported in F9 resolves it: the graph admits a separating cycle even though it also admits a nonseparating one.

The 2013 constructions at 46 and 68 vertices are consistent with both components of the claim sheet.

The numerical disagreement between the 1985 table and A007084 concerns a different graph class.

****Confidence:**** Medium-high that the examined literature contains no contradiction. This is not a confidence assessment of the lab's computational implementation.

****Basis:**** F2, F5, F9, F12.

### **Q4. Is the object known under another name or in another field?**

****Yes. This is the strongest positive finding of the search.****

The most useful established formulations are:

| Vocabulary | Exceptional object |
| --- | --- |
| Noncrossing Euler tours | All three face-colour contractions lack such a tour |
| A-trails | No contracted colour class produces a graph admitting an A-trail |
| Permeating subtrees | No complementary pair of permeating subtrees places two whole colour classes on opposite sides |
| Induced-tree partitions | No two-tree vertex partition separates two classes of the proper 3-colouring |
| Canonical perfect matchings | Every Hamiltonian cycle omits at least one edge from each canonical matching |
| Spherical Latin bitrades | Corresponding main classes of size $k$, with the dual Hamiltonian restriction |

Repeating the prior-art search in those vocabularies recovered the exact 2006 characterization and the stronger 2013 construction.

It did not recover the proposed numerical enumeration.

****Confidence:**** High for the equivalences; medium for the negative search result in alternative vocabularies.

****Basis:**** F1–F3, F6–F9, F13.

### **Q5. Is someone working on it now?**

****Yes, on closely related questions. No evidence of the identical enumeration was found.****

The period examined was 29 November 2024–29 November 2026.

| Date | Researchers or project | Relevant activity |
| --- | --- | --- |
| 2025 | Bekos, Kaufmann, Pfister | Hamiltonian and subhamiltonian cycles preserving canonical edge colours |
| August 2025 | Schnieders | Hamiltonicity under face-degree restrictions |
| July 2026 | AustinBGibbons/barnette | Exhaustive Hamiltonian-cycle counts and extremal properties |
| August 2026 | Lennart Rudolph | Explicit counterexample involving all three canonical edge-colour classes |
| September 2026 | OpenAI mathematical research | Announced general Hamiltonicity proof via dual tree partitions |
| October 2026 | Zhentao Li | Exposition and prescribed-edge-avoidance strengthening |

Of these, ****Rudolph's work and the AustinBGibbons computational repository present the closest potential overlap**** with the lab's project.

The former addresses a different quantifier structure, while the latter is known from its inspected public notes to investigate different enumeration statistics.

****Confidence:**** High that related research is active; medium-low that no currently public project contains the same enumeration.

****Basis:**** F8–F11.

## **Verdict**

# **partly-known**

Prior mathematical property and existence constructions established; exact enumeration not located.

Feder and Subi explicitly characterized the same face-colour-separating Hamiltonian cycles in 2006. Alt, Payne, Schmidt and Wood established stronger qualitative obstructions in their 2013 preprint, and their published construction directly yields a two-colour obstruction on 46 vertices. Thus neither the mathematical property nor the existence of exceptional Barnette graphs is new. However, the claimed minimum order of 40 vertices, the enumeration through order 52, and the universal one-colour observation through order 52 were not found in the accessible independent literature. Subject to the incomplete OEIS draft search and citation-index coverage, those finite computational results are candidates for original contributions.

### **Implications for an OEIS submission**

I would recommend presenting the contribution as a new ****enumeration of a previously studied obstruction****, rather than claiming discovery of the obstruction itself.

A suitable sequence definition would be:

Number of nonisomorphic cubic 3-connected bipartite planar graphs on $2n$ vertices having no Hamiltonian cycle that separates two entire colour classes of their proper face 3-colouring.

Offset

4,17

Initial terms

0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 2, 0, 8, 88, 75, 1032, 3817

The natural references are Feder–Subi, Alt–Payne–Schmidt–Wood, Bagheri–Fleischner–Feder–Subi, and the 1985 enumeration paper.

Providing machine-readable certificates for the two 40-vertex graphs would substantially strengthen the submission, especially if accompanied by the results of all three face-colour-contraction tests for each graph.

The universal one-colour observation should be stated separately from the sequence definition and explicitly restricted to orders at most 52.

## **Not covered**

This search has not satisfied every element of the lab's prescribed search protocol. The following limitations must remain attached to its verdict.

| Area | Limitation | Significance |
| --- | --- | --- |
| OEIS native search | Direct whole-sequence, shifted-sequence, middle-term and difference searches were blocked or inaccessible | High |
| OEIS history | Full revision history and pending drafts were not retrieved | High |
| OEIS contextual entries | Four automatically generated context links were inaccessible; four adjacent entries were not fully inspected | Low–medium |
| zbMATH Open | Native database results unavailable; indexed searches were used instead | Medium |
| Google Scholar and citation indexes | Comprehensive native result sets and complete citing-paper lists were not obtained | Medium–high |
| Citation closure | Backward and forward citation chasing was performed, but not to a demonstrated fixed point at which a complete new round added nothing | Medium–high |
| arXiv | All-year search and recent searches performed; native date-filtered search unsuccessful, and not every returned paper inspected in full | Medium |
| Latin-bitrade literature | Cavenagh–Lisoněk full text unavailable; Wanless's work and all subsequent bitrade enumerations not exhaustively examined | Medium |
| OEIS linked literature | Every linked work, including peripheral chemistry and aperiodic-system references, was not examined in full | Low–medium |
| GitHub | Indexed repositories and selected research notes inspected; exhaustive code, branch, issue and commit-history searching not performed | Medium |
| Zenodo | Relevant manuscript retrieved elsewhere; complete native repository search and certificate archive inspection not completed | Medium |
| House of Graphs | Database interface required JavaScript; no complete structural-property query performed | Medium |
| SeqFan and Erdős Problems | Indexed searches attempted; complete native archive retrieval not established | Medium |
| Languages | Limited German, French and Russian terminology searches; no systematic Polish, Czech, Chinese or Japanese literature search | Medium |
| Talks and unpublished work | No exhaustive survey of conference recordings, seminar slides, dissertations or unpublished correspondence | Medium |
| Computational verification | The complete enumeration through order 52 was not independently reproduced | High for correctness verification |
| Search reproducibility | Exact per-query result and screening counts were not retained for all batched searches | Medium |

No registration, correspondence, OEIS edits, repository modifications or other external writing actions were undertaken.

****Final assessment:**** There is credible evidence that the proposed numerical sequence is original, but the available search does not justify an unqualified priority claim. The most important established predecessor is Alt et al.'s 2013 construction, and the most important unresolved administrative check is the OEIS's native sequence search and pending-draft history.
