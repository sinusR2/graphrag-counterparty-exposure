# Design Decisions

Why this system is built the way it is. Written phase by phase as decisions are made and
validated, rather than reconstructed at the end.

Sections 1–4 come from Phase 1 (data reconnaissance), sections 5–11 from Phase 2 (choosing
the target group). Where Phase 2 proved a Phase 1 statement wrong, the earlier section is
corrected in place and marked.

---

## 1. Data sources

The system answers questions about corporate ownership exposure: given a legal entity,
what is the total exposure to the group it belongs to, including everything that group
ultimately controls, grounded in evidence from filed documents.

Answering that requires three sources, because no single one is sufficient.

**A note on terminology.** GLEIF publishes two tiers of data. **Level 1** is reference data
about an entity in isolation — legal name, legal form, registered address, jurisdiction,
local register number. **Level 2** is relationship data: which entity consolidates which.
The numbers refer to the *kind* of data, not to a position in an ownership hierarchy —
Level 2 covers relationships at any depth, and there is no Level 3.

| | GLEIF Level 1 | GLEIF Level 2 | Companies House | Filed accounts |
|---|---|---|---|---|
| Legal identity (name, form, jurisdiction, address) | ✓ | — | ✓ | ✓ |
| Global identifier (LEI) | ✓ | — | — | — |
| Local register number | ✓ | — | ✓ | — |
| Parent/child relationship | — | ✓ | — | ✓ |
| Control bands (25–50 / 50–75 / 75–100%) | — | — | ✓ | — |
| **Exact ownership percentage** | — | — | — | **✓ (only source)** |
| Pointers to filed documents | — | — | ✓ | — |

**GLEIF** provides the ownership backbone. Every entity carries a Legal Entity Identifier,
and Level 2 records declare consolidation relationships between them. This is the
structural skeleton the graph is built on. *(Refined in Phase 2: the skeleton records
consolidation, which is control, not the legal ownership chain, and it covers only
entities that hold an LEI — see sections 8 and 9.)*

**Companies House** provides the UK regulatory layer: people with significant control
(PSC), and pointers to filed accounts.

**Filed accounts** provide everything the structured sources cannot.

The concrete Companies House API surface — endpoints, Basic authentication, and the
two-host redirect flow needed to retrieve a filed document — is recorded in
[`api_exploration_companies_house.http`](api_exploration_companies_house.http), runnable
with the VS Code REST Client extension. GLEIF needs no authentication and its records
self-describe their own relationship links, so no equivalent file is required for it.

### Why the backbone is built from GLEIF first

An alternative approach to building a knowledge graph from documents is to hand documents
to a language model and let it produce nodes and relationships freely. That suits domains
with no authoritative source, where approximate relationships are still useful.

This domain has legal identifiers and demands precision — a duplicated or unmatched entity
does not degrade an exposure figure gracefully, it makes it wrong. Building the backbone
from GLEIF first means every node arrives with an LEI already attached, which converts
document extraction from open-ended *construction* into constrained *matching*.

The governing principle throughout: **deterministic where there is a defined right answer,
a language model only where judgment is genuinely required.**

---

## 2. Ownership percentages are extracted, never sourced

The most consequential finding from data reconnaissance, because it shapes the rest of the
architecture.

**Neither structured source carries an exact ownership percentage.**

GLEIF Level 2 has no percentage field populated at all. This is structurally coherent
rather than a gap in the data: Level 2 records a *consolidation* relationship, which is a
yes/no accounting fact about whose financial statements an entity appears in — not a
shareholding.

Companies House PSC data gives only bands (`ownership-of-shares-25-to-50-percent` and
similar), never a figure. The PSC regime exists to disclose *who has significant control*,
and a band is sufficient for that purpose.

So the only place an exact percentage exists is inside the related-undertakings note of a
filed set of accounts — unstructured prose and tables, in a PDF.

**Consequences, all of which are deliberate:**

- Language-model extraction from documents is not an optional enhancement to this system.
  It is the only path to the numbers that effective-ownership arithmetic requires.
- Every percentage in the graph is therefore an *extraction*, not an authoritative figure,
  and is stored with provenance: which document, which page. An answer that cannot be
  traced back to a source page is not a grounded answer.
- Where PSC bands overlap with an extracted percentage, the band is used as a check on
  the extraction. This is why Companies House ingestion is built before document
  extraction, not after. *(Revised in Phase 2: a plausibility check, not ground truth —
  bands are self-declared, can contradict each other or omit an owner, and can name an
  indirect owner; see section 8.)*

A further note on PSC: the `natures_of_control` field mixes three different kinds of claim
in one array — share ownership, voting rights, and the right to appoint directors. Only
the share-ownership entries are treated as ownership. Voting rights measure something else,
and conflating them would corrupt the model.

---

## 3. The graph deliberately contains two node shapes

*(Phase 2 found a third — an entity with neither an LEI nor a Companies House number; see
section 8.)*

GLEIF is global. Companies House covers the UK only. A GLEIF ownership family
therefore reaches entities registered in Ireland, the United States, Luxembourg and
elsewhere, for which no PSC record and no UK filing exists.

A related point that is easy to get wrong: GLEIF's local register identifier is the
entity's number *in its own register* — a CRO number for an Irish entity, a state file
number for a US one. It is not a Companies House number and will not resolve against the
Companies House API. Entities are therefore routed by **registration authority**, not by
jurisdiction string.

**These entities are kept in the graph, not dropped.** Removing them would sever any
ownership chain passing through one — a UK entity owned via an Irish holding company by
another UK entity — and silently under-report exposure. They are loaded from GLEIF Level 1
alone: identity, and their position in the ownership structure, with no control data and
no documents.

The cost is that the graph contains two legitimate node shapes, and no code downstream may
assume Companies House properties exist on every node. That is a real constraint, accepted
deliberately, because the alternative produces wrong answers rather than incomplete ones.

---

## 4. Known limitations

Stated openly, because each one bounds what the system's answers mean.

**A GLEIF family is not a corporate group.** It is the subset of the group holding LEIs.
Entities acquire an LEI for regulatory reasons — derivatives trading, securities issuance,
transaction reporting — not according to their position in an ownership chain. Intermediate
holding companies that never needed one are simply absent from the structure.

**Chains can be truncated by identifier availability.** Where an entity declares a parent
that has no LEI, GLEIF records a reporting exception rather than a relationship. A real
parent exists; the data stops there. Traversal terminates on that exception as a normal
condition, but the resulting picture is incomplete for a reason that has nothing to do
with actual ownership.

**Percentages are model extractions.** See section 2. They carry provenance and are
checked against PSC bands where the two overlap, but they are not authoritative figures
and are not presented as such.

**Non-GB entities carry identity only.** They appear in the ownership structure but
contribute no documents and no control data.

**The two structured sources disagree in places, by design.** GLEIF Level 2 is
consolidation-based, reflecting accounting treatment; PSC is control-based, reflecting
voting rights and share ownership. They measure different things. Divergence between them
is recorded as a finding rather than resolved as an error — the common causes are
differences in consolidation scope, restructuring between filing dates, nominee
arrangements, and the natural-person boundary, at which GLEIF stops and PSC does not.

---

## 5. The questions the system answers

Fixed in Phase 2, after the data had shown what is and is not knowable. Every later phase
serves one of these; a feature that serves none is out of scope. Given a counterparty X:

1. **Group:** which group does X belong to, and who is its top controlling parent?
2. **Membership:** which entities does that group control, each with the evidence for
   its membership?
3. **Exposure:** what is my total exposure to the group? The sum of the exposures to every
   controlled entity, each counted in full. (A bank's exposure data is not public; the
   project uses a small synthetic exposure table, labelled as such.)
4. **Chain:** how is X held — the chain from the top parent down to X, with a source for
   each link?
5. **Economic interest:** what share of X does the group own? The product of the economic
   shares along the chain, reported next to the exposure, never multiplied into it
   (section 9).
6. **Boundary:** is Y part of the group — yes, no, or held but not controlled?
7. **Evidence:** what do the filings say about X?

The comparison against plain vector search (Phase 8) is expected to favour the graph on
questions 2–6 and to show no difference on 1 and 7.

---

## 6. Choosing the target group

### What the target needed

- **15–25 entities registered at Companies House**, the UK register, so that each has
  PSC records and filed accounts.
- **LEIs for those entities**, because only LEI holders appear in GLEIF's consolidation
  data. In practice this points to groups active in capital markets.
- **At least three levels of consolidation depth** within the Companies House subset, so
  that multi-hop questions matter. Measured on GLEIF's parent–child links, keeping a link
  only where both ends are at Companies House.
- **At least one partly-owned subsidiary**, where control and economic ownership diverge:
  the whole entity counts towards the group, but only part of it is owned. It has to be a
  *subsidiary*: joint ventures and associates are not consolidated and never appear in a
  GLEIF family.
- **Legible filed accounts** — the only source of exact percentages and of each
  company's immediate parent (sections 7 and 8).

### How candidates were screened

A screening script ([`scripts/screen_candidates.py`](../scripts/screen_candidates.py))
does the structural part in one run per company name: a GLEIF name search (operating
companies only, no funds) resolved to the top parent with the largest family, a count of
that family by registration authority and LEI status, and a walk down the parent–child
links measuring depth within the Companies House subset. 23 groups were screened in three
batches: banks, retailers, oil and gas, telecoms, construction and engineering, utilities,
insurers and asset managers.

The most useful finding of the screening was negative. **The size of a GLEIF family
tracks capital-market activity, not group size.** Mid-size construction, services and
engineering groups list dozens of subsidiaries in their accounts but had between one and
ten LEI holders each; the water utilities had five to eight. Families of 15 or more were
found only where entities trade derivatives or issue securities: banks, insurers, asset
managers and energy companies.

One blind spot of the name search, accepted knowingly: a group is found only through
matches registered at Companies House. A group whose top parent does not match the search
name, and whose matching entities are all registered abroad, would be missed. Searching by
the parent's own legal name, as here, makes this negligible.

| Group | Why it was not chosen |
|---|---|
| Tesco | Too flat: one chain, with a single entity at the third level, and no partly-owned holding |
| Barclays | Too large (over 100 entities in GLEIF, 62 at Companies House), and its depth exists only from the very top, so no subtree keeps three levels |
| Schroders | Deep, but it had just been taken over (completed September 2026), and its partly-owned holdings report no parent to GLEIF, so they sit outside its GLEIF family |
| Shell, National Grid | Thin: depth only along one branch, with a lapsed LEI on it |
| Phoenix Group | Large but shallow |
| Legal & General | Most of its family is Irish-registered fund vehicles |
| Mid-size industrial groups | Too few LEI holders (see above) |

### Why Centrica

Centrica plc (LEI `E26EDV109X6EEPBKVH76`, company number `03033654`) fits: 21 Companies
House entities across three levels in GLEIF, with Spirit Energy Limited 69% owned (the
remaining 31% is held by Stadtwerke München). Spirit Energy's whole subtree — seven
subsidiaries — is therefore partly owned.

More importantly, one short chain shows in one place how the public sources disagree:
GLEIF skips the intermediate holding companies, which have no LEI; the PSC register looks
through an Irish holding company and names Centrica plc as the owner; and at the edge of
the group, Centrica's joint ventures and associates (held at 15–50%, not controlled) test
where the group ends. Section 8 shows the chain.

### The distractor

The comparison in Phase 8 needs one company in the graph with **no ownership path** to the
target, close enough in name and subject that plain similarity search retrieves it.
Without one, every traversal returns the whole graph and graph-filtered retrieval filters
nothing.

The distractor is **UK Energy Group PLC** (`05299925`, LEI `213800IZP9HKGVLHQ907`).
Independence was checked from both sides: GLEIF reports no parent and no children for it,
Companies House shows no person with significant control (only statements), and it is not
among Centrica's related undertakings. Its latest report covers hydrogen-ready underground
gas storage and legacy oil and gas wells — the vocabulary of Centrica's gas-storage
companies and of Spirit Energy. One question tests the distractor, the group boundary and
completeness together: *which companies in the Centrica group are involved in gas storage?*
The answer has three controlled storage companies, one associate (held, not controlled),
and UK Energy Group, which is unrelated.

It also brings a real entity-resolution case: the company was renamed from UK Oil & Gas
PLC on 4 September 2026. GLEIF still shows the old name, and the accounts were filed under
it, so linking the document to the node needs the previous names. Matching by company
number works; matching by name alone fails.

---

## 7. Filed accounts arrive as scans

Companies House serves filed accounts that are not in the machine-readable iXBRL format
as PDFs generated from stored TIFF images: no text layer, no fonts. That applied to every
set of accounts checked, from a 41-page subsidiary filing to a 493-page bank report.
(Forms filed electronically, such as confirmation statements, do come as text.) Software-only
filing, which would produce structured iXBRL, is planned to become compulsory only from
April 2028.

**Decision: accept scanned filings and read them in two layers.**

- **Local OCR (Tesseract) for navigation and search.** Every page is converted to text
  once, cheaply and deterministically. The text is used to *find* pages and as the chunk
  text for retrieval. OCR errors are tolerable there: a misread word still lets a heading
  be found.
- **A multimodal model reads the pages that matter.** The page images of the target
  sections go to the model for structured extraction. **Percentages are never taken from
  OCR output** — in testing, OCR turned 77.4% into "774%" and 77% into "7%", and tables
  came out unreadable.

The same principle as everywhere else: a cheap deterministic pass first, the model only
where reading quality matters.

---

## 8. No single source holds the ownership chain

The central finding of Phase 2, and the strongest argument for a knowledge graph. Each
public source answers a different question, and none of them contains the chain from
Centrica plc down to one of Spirit Energy's subsidiaries:

| Source | What it says | Why |
|---|---|---|
| GLEIF | Centrica plc → Spirit Energy → Spirit Energy Treasury | Records the *nearest parent that prepares consolidated accounts*. Intermediate holding companies are exempt from preparing them, and here have no LEI either, so they are skipped |
| PSC register | Centrica Holdings is owned by Centrica plc | Names the nearest *registrable* owner, which must be a UK company or one listed on a recognised market. An unlisted Irish company is neither, so the register looks through it |
| PSC register | Spirit Energy has one owner, at 50–75% | Self-declared; the 31% co-owner is missing |
| Group accounts (related-undertakings note) | Every subsidiary, joint venture and associate, with the *group's effective* interest | Lists membership, not links |
| Each company's own accounts | One link each: its immediate parent, or its holdings | The only source of the immediate parent and the exact percentage at each link |

Combined, the legal chain at 31 December 2025 is:

```
Centrica plc
 └─ 100% ─ Centrica Ireland Holdings Limited   (Ireland; no LEI, no Companies House number)
     └─ 100% ─ Centrica Holdings Limited
         └─ 100% ─ GB Gas Holdings Limited
             └─ 69% ─ Spirit Energy Limited
                 └─ 100% ─ Spirit Energy Treasury Limited
```

Six levels where GLEIF shows three, with a UK → Ireland → UK passage in the middle — the
case anticipated in section 3, found on the demonstration chain itself.

**Consequences for the design:**

- **Three relationships, kept apart.** Consolidation (GLEIF), significant control (PSC)
  and direct ownership (documents) are stored as separate relationship types, each with
  its source. A PSC owner is not necessarily a direct owner.
- **Reconciliation is an explicit step**, done by rules, not by hand: where the registers
  disagree or skip levels, the owned company's own accounts are read for its immediate
  parent, and the result is stored with the source that settled it. The chain above,
  verified by hand in Phase 2, becomes an acceptance test: the pipeline must rebuild it
  unaided.
- **A third node shape.** Centrica Ireland Holdings has neither an LEI nor a Companies
  House number. Entities are keyed by LEI where one exists, otherwise by their number in
  their own register.
- **The case for the graph.** Plain retrieval returns fragments, some of them
  contradicting each other, with no way to tell which source's meaning applies. The graph
  is the only place where the reconciled chain exists, with a citation for each link.

---

## 9. Control decides the group; ownership does not weight exposure

Two different quantities sit on an ownership link, and they are never mixed.

- **Control** — a majority of votes, or consolidation as a subsidiary — decides group
  membership. Every controlled entity belongs to the group, and the exposure to it counts
  **in full**: a loan to Spirit Energy Treasury counts 100% towards the Centrica group,
  not 69%. This mirrors the credit-risk notion of a group of connected clients, in which
  control is defined by reference to accounting consolidation. Control is a test applied
  link by link; it is never multiplied.
- **Economic interest** — the share of ordinary equity — is what multiplies along a chain:
  Centrica's look-through interest in Spirit Energy Treasury is
  1.0 × 1.0 × 1.0 × 0.69 × 1.0 = 69%. It answers a different question and is reported
  next to the exposure, never inside it.

Each percentage is stored with its basis (votes or shares). At Spirit Energy the two
coincide — 69% of the votes and exactly 69% of the ordinary shares — but not everywhere:
Centrica's accounts list GF One and GF Two Limited under "100% voting rights" with a note
that they are 75% owned.

**Membership comes from the group's own classification.** GLEIF records consolidation, so
it is the right *kind* of relationship, but it covers only entities with an LEI. The
complete list is the group's related-undertakings note (for Centrica, roughly 150–200
entries), which classifies each entity. That is where the graph makes real decisions:

- **in, counted in full:** every subsidiary, including those held at 69%, 75% or 80%;
- **out, despite a stated percentage:** eight joint ventures (for example Garden Topco
  Limited at 50% — joint control is not control) and seven associates held at 15–38%
  (for example Lake Acquisitions Limited, the holding company of EDF's UK nuclear fleet,
  at 20%);
- **from the other side:** Spirit Energy is not part of Stadtwerke München's group at 31%.

The project takes the group's audited classification rather than making accounting
judgements of its own.

---

## 10. Built from a dated snapshot

The structure that justified choosing Centrica may change while the project runs: Spirit
Energy sold most of its remaining North Sea assets in October 2026, and a buy-out of the
minority stake or a wind-down would change the registers. So the graph is built from a frozen,
dated snapshot rather than from the live APIs:

- a *fetch* step saves every raw API response unchanged, in a folder named by date;
- a *load* step builds the graph only from those files, and stores the snapshot date, so
  every answer is "as of" that date.

Filed accounts are permanent documents and need no freezing; only the registers do. The
side effects are welcome: re-runs without API calls, offline work, and real responses as
test fixtures.

---

## 11. Known limitations added in Phase 2

**Accounts and registers describe different dates.** The accounts are as at 31 December
2025; the registers are as at the snapshot date. A change in between — such as a
subsidiary sold after the year end, which the accounts sometimes footnote — makes the two
disagree. Answers state both dates.

**The PSC register is incomplete and unchecked.** Spirit Energy's 31% co-owner does not
appear at all, and one register examined during screening showed bands summing to over
125%. PSC is used as a plausibility check, never as ground truth.

**Exact percentages are year-end figures from the accounts.** Confirmation statements
usually list shareholders only when they changed, so they are a cross-check where
available, not a source.

**Exposure amounts are synthetic.** The aggregation logic is real; the amounts it adds up
are an illustrative table, because a bank's exposures are not public.
