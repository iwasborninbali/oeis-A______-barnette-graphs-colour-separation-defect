# Prior art and credit

On 2026-11-13 the OEIS JSON searches `0,0,0,0,0,2,0,8,88`, `0,0,2,0,8,88`, `2,0,8,88`, and `Barnette face colour separation defect` each returned `null` (zero results). The first two omit leading zeros; the last numeric query starts at the first nonzero term. The many leading zeros make search inconclusive. [A007083](https://oeis.org/A007083) counts all graphs in the class, not just those with the defect. [A216800](https://oeis.org/A216800) contains some of the same small values but counts a different object. No claim of OEIS novelty follows from these searches.

Alt, Payne, Schmidt and Wood, [“Thoughts on Barnette's conjecture”](https://ajc.maths.uq.edu.au/pdf/64/ajc_v64_p354.pdf), Australasian J. Combin. 64 (2016), 354–365, Theorem 4 and Lemma 5, establish examples in dual terms for which no Hamiltonian cycle separates the two colours; the qualitative failure of universal separation was known. Their Theorem 4 is stronger than merely asserting positive defect. On p. 361 the authors mention examples without separating triangles but omit details. The source research notes a potential omitted step in the printed proof; this repository does not verify that proof or the precise size of their examples.

Holton, Manvel and McKay, “Hamiltonian cycles in cubic 3-connected bipartite planar graphs”, J. Combin. Theory B 38 (1985), 279–297, investigated Hamiltonicity of this graph class. Brinkmann and McKay, “Fast generation of planar graphs”, MATCH 58 (2007), 323–357, describe plantri's generator. A007083 supplies an independent published census of class sizes, not a verification of the separation property.

The lab source ledger attributes the August 2026 census and stored graphs to vtora; `verify_B.py` and `cyc4.py` are lab checks. Whether the particular order-by-order defect table was previously known has not been established.

Full-term and shifted OEIS JSON searches on 2026-11-13 also returned `null` (zero results): `0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,2,0,8,88`, `0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,2,0,8,88`, and `0,0,0,0,0,0,0,0,0,0,0,0,0,0,2,0,8,88`.

## Literature search of 29 November 2026 (`athanor-oeis/LITERATURE-SEARCH.md`)

**Claim sheet.** The number of Barnette graphs on 2k vertices with no Hamiltonian cycle that has all faces of one
colour inside and all faces of another colour outside: 0 up to 38 vertices, then 2, 0, 8, 88, 75, 1032, 3817 for
40 to 52 vertices. Sentinel (withheld from the agent): Alt, Payne, Schmidt and Wood (2016).

**Passes.** (1) A ChatGPT agent, blind brief: `prior-art/2026-11-29-chatgpt/` (`REPORT.md` verbatim;
`IDENTIFIERS.md`: 31 identifiers, 30 resolve). It found the sentinel (its F2) and an earlier source we did not
have. (2) The guide: 13 queries, `prior-art/2026-11-29-guide/`.

**Findings resolved by the guide** (29 Nov 2026): T. Feder and C. Subi, On Barnette's conjecture, manuscript of
20 Feb 2008 (theory.stanford.edu/~tomas/barnew.pdf; first as ECCC report TR06-015, 2006), Proposition 3: "G has a
Hamiltonian cycle with red faces in one side, blue faces in the other side, and green faces in either side, if and
only if the reduced graph H obtained by collapsing green faces has a noncrossing Euler tour", with two equivalent
forms by spanning trees of green faces. This is exactly the cycle of our definition, studied twenty years before us.

Reported by the agent and not opened by the guide: the construction of Alt, Payne, Schmidt and Wood gives a graph
with the obstruction on 46 vertices (consistent with our 88 graphs there, and above our least order 40); Bagheri,
Feder, Fleischner and Subi, arXiv:1806.06713 (A-trails); Latin bitrades as an equivalent language; recent claims of
proofs of Barnette's conjecture and a 16-vertex example of 2026 that does not contradict our zeros.

**Verdict: `partly-known`.** The property is Feder and Subi's (2006), and graphs without such a cycle were known
(2013, 46 vertices and more). The least order 40, the counts for 40 to 52 vertices and the zeros below:
`not-found` in the sources and queries listed, as of 29 Nov 2026.

**What follows.** The sequence can be submitted as a new entry, described as an enumeration of a known obstruction,
with references to Feder and Subi and to Alt, Payne, Schmidt and Wood; the README credits Feder and Subi.

**Limits.** Google Scholar, Semantic Scholar and MathSciNet not reached; pending drafts in the OEIS not examined.
