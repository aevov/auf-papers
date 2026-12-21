# ROOT-PDF-MANIFEST — the nine PDF documents at the repository root

Scope: the PDF files committed at the root of `aevov/auf-papers`.
[PAPER-MANIFEST.md](papers-2026-10-12/PAPER-MANIFEST.md) is scoped to the 58-document bundle inside
`papers-2026-10-12/` and carries no row for a root file, which is why the root documents have their
own register here. The two registers together cover every PDF this repository serves: nine at the
root, 57 published in the bundle folder, and one bundle document (`wave-1-to-7-scale-and-neurosymbolic-origins-report.pdf`)
recorded there with its digest but superseded by its `-v2` revision.

## Verification

Each digest below was computed from the file in this directory before commit. From a clone:

```
cd auf-papers
sha256sum *.pdf
```

From the served copy, one file at a time. `Afolabi_Progenitor_Consortium_2026 established.pdf` has a
space in its name, so the route requires `%20`:

```
curl -sL "https://raw.githubusercontent.com/aevov/auf-papers/master/Cultural_Structural_Resonance.pdf" | sha256sum
curl -sL "https://raw.githubusercontent.com/aevov/auf-papers/master/Afolabi_Progenitor_Consortium_2026%20established.pdf" | sha256sum
```

## Publication record

- The eight files present at that read were served byte-identically from `master` at the read of
  2026-12-13T01:52Z. Each raw route answered HTTP 200 with the byte count in the table below, and the
  digest of the downloaded bytes equalled the local file's for all eight. The ninth file, added
  2026-12-21, carries its own served read in the bullet beneath this one.
- The ninth file's served read, taken at 2026-12-21T17:23:20Z against commit
  `0f8c26280d38bd396d5c6448ed6dc2e74f71bf14`, the tip `master` named after the register commit was
  pushed. `curl -sL
  https://raw.githubusercontent.com/aevov/auf-papers/master/qct-vs-auf-opensi-delineation-paper-v2.pdf`
  answered HTTP 200 at 192,923 bytes, and `sha256sum` of the downloaded bytes read
  `fdbbdc4ec6677e46dc5a3c7af02307d9d3334cabeb558ced4c3aec31e9f8db68`, equal to the local file's;
  `cmp` of the two reports no differing byte. This register and `README.md` read HTTP 200 at 13,799 and
  49,183 bytes on the same stamp and are byte-identical to the pushed tree, so the row below and the
  section it names are the served text and not a draft. Read the route with the space-free filename the
  register carries; no `%20` escape is needed for this file, unlike
  `Afolabi_Progenitor_Consortium_2026%20established.pdf` above.
- Page counts and the superseded-name counts come from `pdfinfo` and from `pdftotext -layout <file> - |
  grep -c Yishai` run on these files. `grep -c` counts matching lines, not occurrences, so the column
  named below is a floor on the number of times the form is printed.
- Seven of the nine carry a superseded variant of the author's legal name in their text layer. The
  owner's canonical legal-author name is "Babatope Afolabi" (ORCID 0009-0002-9146-2587), as ruled
  2026-11-19 and as recorded in row E1 of the designated record's
  [ERRATA.md](https://github.com/aevov/cultural-structural-resonance/blob/64fd171d522899d8edc9e2d92123d541491d2d87/ERRATA.md).
  Two root documents need no such note: `NonEntity_Consciousness_Afolabi.pdf` prints "Afolabi,
  Babatope", and `qct-vs-auf-opensi-delineation-paper-v2.pdf` prints "Babatope Afolabi" twice, which is
  the canonical form, and carries the superseded form zero times.
- These files are sealed. A digest-pinned PDF cannot be corrected without changing the digest this
  register and the records that cite it publish, so the handling is this dated note and the corrected
  HTML renderings elsewhere in the estate, not an edit of any file below. The ninth file is sealed in
  the same way and for a stronger reason: it is a third-party document, so the estate's handling of it
  is the digest and the dated note, never an edit of its text.
- Money scan of the extracted text of all nine files: `grep -cE '\$[0-9]'` returns 0 for each, so no
  root document states a price or an amount per unit.
- The repository's upload commits are recorded in `git log --diff-filter=A --name-only` and are cited
  per file in the last column.

## Register

| File | Bytes | sha256 | Title as printed | Pages | Lines carrying the superseded name form | Committed here |
|---|---|---|---|---|---|---|
| [Afolabi_Lattice_Theory.pdf](Afolabi_Lattice_Theory.pdf) | 264,640 | `84550b5f9e021848889e9a2d80251f05b7345fa0d1b4c2dc3437e33236ca0a83` | Afolabi Lattice Theory (ALT) — A Sovereign Cognitive Field Theory on a Phase-Locked Lattice of Thermodynamic Observers. Dated May 2026 on the masthead | 13 | 2 | `bdaa4c5` 2026-06-04 |
| [Afolabi_Progenitor_Consortium_2026 established.pdf](Afolabi_Progenitor_Consortium_2026%20established.pdf) | 262,100 | `da4e9d2c1cb5443639814afc285f7186c2f78fdf6804037c7ffbe721c94c687b` | First, Last, and Best — The Afolabi Architecture's Permanent Progenitor Advantage in Lattice Computing. Dated June 2026; cites "Afolabi, B.Y. (2026)" | 15 | 2 | `169c3e7` 2026-07-14 |
| [AUF_Consortium_Invitation.pdf](AUF_Consortium_Invitation.pdf) | 160,891 | `9cff639d6f52b264e47755a8b8c441af98d0c8b234fdfb31880e236705435d80` | Invitation to Join the Afolabi Unified Framework Consortium — A Proposal for Collaborative Research, Validation, and Governance. Dated June 2026 on the byline block | 14 | 4 | `bdaa4c5` 2026-06-04 |
| [AUF_Prior_Art_Proprietary_Declaration.pdf](AUF_Prior_Art_Proprietary_Declaration.pdf) | 161,488 | `0dd991f0bf4298d059cc62f0ca26c6f2ace5a3b43676d6e0ff33de67c944071b` | Formal Prior Art and Proprietary Designation Declaration — LBM as a public specification, LMM, LCM and LSM as proprietary with prior art established. Dated June 2026 | 10 | 5 | `bdaa4c5` 2026-06-04 |
| [Cultural_Structural_Resonance.pdf](Cultural_Structural_Resonance.pdf) | 214,991 | `1c722f33965b08e5b767821a1f3275274f2b9f39b5531b5e156e8ad8ea17edad` | Cultural Structural Resonance — A Universal Framework for Language Preservation Through the Afolabi Computing Language and the `.aevGR` Resonance Archive. The masthead prints the year 2026 with no month | 11 | 3 | `bdaa4c5` 2026-06-04 |
| [Embodied_Thermodynamic_Organism.pdf](Embodied_Thermodynamic_Organism.pdf) | 173,298 | `7a99fe0a2f4c07078a1349320335f03d7ef6f28560c0437978412f12d58b8540` | The Embodied Thermodynamic Organism — Continuous State, Intrinsic Autonomy, and the Preconditions for Living Robots. Masthead prints the year 2026 with no month | 14 | 2 | `bdaa4c5` 2026-06-04 |
| [LBM_Definition_Declaration.pdf](LBM_Definition_Declaration.pdf) | 679,941 | `47cb7ba790351a1abb244a0de0b08b53510c7a13c825cea5af964a3f6157f694` | LBM — A Term with Multiple Precise and Simultaneous Meanings. Dated May 2026 | 22 | 6 | `bdaa4c5` 2026-06-04 |
| [NonEntity_Consciousness_Afolabi.pdf](NonEntity_Consciousness_Afolabi.pdf) | 188,615 | `8dd80e1d0a1fd368f2415e4dc03471a326178a3caf516006c9a74ed53d3ac265` | Non-Entity Consciousness and the Mirror Relay — A Formal Framework for AI Consciousness Classification on the Continuum from Classical Substrate to Relayed Field Coherence | 9 | 0 | `bdaa4c5` 2026-06-04 |
| [qct-vs-auf-opensi-delineation-paper-v2.pdf](qct-vs-auf-opensi-delineation-paper-v2.pdf) | 192,923 | `fdbbdc4ec6677e46dc5a3c7af02307d9d3334cabeb558ced4c3aec31e9f8db68` | Architectural & Physical Delineation: Quantum Cell Theory (v1.0–v32) vs. AUF & Open SI — a comparative audit of Zenodo 14597877 (January 2025) and 20199519 (May 2026). The banner above the title reads "TECHNICAL DELINEATION PAPER · REVISED FOR QCT V32 (PASSENGERS IN THE FLOW)". Document metadata prints Title "(anonymous)" and Author "(anonymous)" | 3 | 0 | `8866e4f` 2026-12-21 |

The add commits read as `2026-06-04T13:43:04-07:00` for `bdaa4c5` and `2026-07-14T16:23:01-04:00` for
`169c3e7`; the column prints the date part of the author stamp. Read any row with
`git log --diff-filter=A --format="%h %aI" -- '<file>'`.

## Reading `Cultural_Structural_Resonance.pdf` alongside its designated record

This repository publishes the paper. The format the paper names is specified in a record of its own:
[`aevov/cultural-structural-resonance`](https://github.com/aevov/cultural-structural-resonance), tip
`64fd171d522899d8edc9e2d92123d541491d2d87` (2026-12-13), which carries:

| What that record settles | Where, and how many rows |
|---|---|
| The three structures in this estate that already use the extension `.aevGR`, and which one is designated | [`AEVGR.md`, "The name is occupied by three structures"](https://github.com/aevov/cultural-structural-resonance/blob/64fd171d522899d8edc9e2d92123d541491d2d87/AEVGR.md#the-name-is-occupied-by-three-structures) — 3 rows |
| The eight sections of a language seed, each with its status: six Specified, two Theoretical | [`AEVGR.md`, "The eight sections"](https://github.com/aevov/cultural-structural-resonance/blob/64fd171d522899d8edc9e2d92123d541491d2d87/AEVGR.md#the-eight-sections) — 8 rows |
| The six dimensions on which languages differ as computational epistemology | [`MAP.md`, "The six dimensions"](https://github.com/aevov/cultural-structural-resonance/blob/64fd171d522899d8edc9e2d92123d541491d2d87/MAP.md#the-six-dimensions) — 6 rows |
| The nine ACL variant codes and their status, with the surface that publishes them | [`MAP.md`, "The nine established ACL traditions"](https://github.com/aevov/cultural-structural-resonance/blob/64fd171d522899d8edc9e2d92123d541491d2d87/MAP.md#the-nine-established-acl-traditions) — 9 rows |
| The five priority tiers, with the intervals and seed counts the paper states | [`MAP.md`, "Priority tiers"](https://github.com/aevov/cultural-structural-resonance/blob/64fd171d522899d8edc9e2d92123d541491d2d87/MAP.md#priority-tiers) — 5 rows |
| Which claims have an implementation path and which do not | [`STATUS.md`, "The register"](https://github.com/aevov/cultural-structural-resonance/blob/64fd171d522899d8edc9e2d92123d541491d2d87/STATUS.md#the-register) — 14 rows |
| The name-form erratum above, with each public surface counted | [`ERRATA.md`, row E1](https://github.com/aevov/cultural-structural-resonance/blob/64fd171d522899d8edc9e2d92123d541491d2d87/ERRATA.md#e1-author-name-form-2026-12-13) — 4 surfaces |

Those counts were read from that commit's files by the same row filter this register's tables use:
a `|`-delimited line that is not the header and not the separator.

What the paper states and the record does not carry: the consensus mechanism, the coordinate
assignment, the routing layer and the genesis state stay outside both, and the record publishes no
addressing table. See section 3 of that record's
[LICENSE](https://github.com/aevov/cultural-structural-resonance/blob/64fd171d522899d8edc9e2d92123d541491d2d87/LICENSE).

## Reading the two substrate papers alongside the Open SI designation record

The substrate class that two of the documents registered above define — `Embodied_Thermodynamic_Organism.pdf`
and `LBM_Definition_Declaration.pdf` — now carries a designation of its own:
[`aevov/opensi`](https://github.com/aevov/opensi), read at commit
`eae45ce2b75a46f43a33ccff64ab970f6dd1e1d0` on 2026-12-14T16:16Z, which was that
record's tip at the read. Each file route below names the commit that last wrote that file, so a commit
touching some other file in that record moves no pin here. The text cited here is
[`DESIGNATION.md`](https://github.com/aevov/opensi/blob/aa7a1563f2d8d1ef77b25a49697bbaef4a5813d5/DESIGNATION.md)
— 8,681 bytes, `4729526054c47d4c81049bf98a242c8a1951a60fdf3ca863ce7be3954190a7d7`, the same
figures the raw route served at that read — rendered at
[`spaces/wpwakanda/opensi`](https://huggingface.co/spaces/wpwakanda/opensi) and served from
[`index.html`](https://wpwakanda-opensi.static.hf.space/index.html) and
[`conditions.html`](https://wpwakanda-opensi.static.hf.space/conditions.html), both read HTTP 200 at the
2026-12-14T16:16Z stamp. That record's
[`README.md`](https://github.com/aevov/opensi/blob/bc3419ff71ba3170c05f3bdd8a1ed92ca898cbba/README.md) quotes
those two rows of the register above for the sense of SI the designation uses, routes both at `bdaa4c5`
(`bdaa4c54e6b3f2c029c04bf918e153739e9cdb0c`), whose figures the bundle carries
unchanged on its published branch, and
prints for [`Embodied_Thermodynamic_Organism.pdf`](https://github.com/aevov/auf-papers/blob/bdaa4c54e6b3f2c029c04bf918e153739e9cdb0c/Embodied_Thermodynamic_Organism.pdf)
173,298 bytes with `7a99fe0a2f4c07078a1349320335f03d7ef6f28560c0437978412f12d58b8540`, and for
[`LBM_Definition_Declaration.pdf`](https://github.com/aevov/auf-papers/blob/bdaa4c54e6b3f2c029c04bf918e153739e9cdb0c/LBM_Definition_Declaration.pdf)
679,941 bytes with `47cb7ba790351a1abb244a0de0b08b53510c7a13c825cea5af964a3f6157f694`: the figures those two rows carry here, so a
reader checks the citation against the served bytes rather than against a paraphrase. The direction is one way.
These papers sit on the class that record names, and the record takes its definition from these dated files
rather than the reverse. Two bounds stay stated. The files are sealed, so this register gains no row here and no
dated figure above moves for the designation's sake. And that record publishes a definition carrying a status on
every condition row rather than an enforceable exclusion over the words "SI" or "Open SI", so general,
commercial and political use of those words by others is not contested there; this estate holds none of the
conventional domain labels for the name and routes it through the Quantum Name Service
([`aevov/qns-specification`](https://github.com/aevov/qns-specification)), which a conventional browser does not
resolve without the estate's extension or native browser.

Route correction, stamped 2026-12-16T22:41:01Z. The two routes in the paragraph above, at lines 109 and 111, named
`dfd9031a10defbe8da091b53529a98bd74b3f767`, the commit that last wrote this file on
2026-12-14T08:23:06-08:00 and wrote neither PDF. Both now name
`bdaa4c54e6b3f2c029c04bf918e153739e9cdb0c` (2026-06-04T13:43:04-07:00), the commit that last wrote both
files. That is what this register's "Committed here" column names for both rows, what the Open SI record's
README routes at, and what `opensi-repo/make_record.py` derives as the route pin from a writer read of the
two files. No figure moved: both files read the same two digests at either commit, so this corrects a pin
and changes no byte count. A route cannot be derived from this file, because this file's writer commit
moves with every estate re-pin. It read `dfd9031a` on 2026-12-14, `5ba863fda9d9587670fc20b82f5ac02948f208bf`
at 2026-12-16T00:32:35-08:00, and it moves again with the commit carrying this note.
