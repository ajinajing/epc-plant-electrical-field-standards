# EPC Electrical Field Standards

**Free field checklists and open MS / ITP / RA sample schemas for electrical and instrumentation engineers working on EPC, power plant, industrial plant and data center projects.**

Maintained by **Selphoria** — built on 30+ years of overseas power plant and industrial plant electrical field practice.

---

## Why this repository exists

Every electrical work package on a plant project needs the same three documents:

| Document | What it does |
|---|---|
| **Method Statement (MS)** | how the work is done — sequence, plant, materials, safety, records |
| **Inspection & Test Plan (ITP)** | what is inspected, by whom, at which hold point, against which acceptance value |
| **Risk Assessment (RA)** | which hazards the work creates and what controls them |

In practice the three are written by three different people at three different times, and they stop matching. A step changes in the method statement, and the ITP row, the hold point and the risk control no longer line up. The client engineer finds it in review and the package comes back — usually in the week you cannot afford it.

This repository publishes the **structure** of that document set openly, so that:

- an engineer can see, before buying anything, exactly how a step number, an inspection status (H / W / R / S / M), an acceptance value and a record form lock together;
- a small contractor or a new QA/QC engineer has a defensible starting point instead of a blank spreadsheet;
- the numbering convention can be adopted as-is, and machine-readable ITP data can be exchanged without everyone inventing their own columns.

The commercial packs contain the full sets. What is here stays free and stays open.

## What is in this repository

| Path | What it is |
|---|---|
| `samples/incident-claim-48h-checklist.md` | A 48-hour field checklist for incidents and claims: what to secure, preserve, notify and quantify in the first two days — the hours that decide whether a claim survives |
| `samples/el-002-mv-lv-cable-itp-sample.json` | 10 inspection rows extracted from the MV & LV power cable laying ITP, as an open JSON schema (one object per inspection step, all columns named) |
| `samples/el-002-mv-lv-cable-itp-sample.csv` | The same 10 rows as a flat CSV, for Excel or any import |
| `LICENSE` | MIT for the schema and the checklist text |
| `NOTICE` | What the MIT licence covers and what it does not (the commercial packs, third-party standards) |

The sample is taken from work package **002 — MV & LV Power Cable Laying**, the most universal of the fourteen electrical work packages: almost every project, in every sector, lays power cable.

---

## The 48-hour incident & claim checklist, at a glance

Full version: [`samples/incident-claim-48h-checklist.md`](samples/incident-claim-48h-checklist.md)

Most claims are not lost in the arbitration — they are lost in the first two days, when the scene is cleaned up, the drum is removed, the shift log is rewritten and the notice goes out three weeks late. The checklist is built in four stages.

### Stage 1 — Hour 0–4: make it safe, then freeze the scene

- Stop the work and isolate. No repair, no re-termination, no "we'll just make it good" before the condition is recorded.
- Make the area safe for others (energised parts, open trench, lifted load, gas, water), and log what was done to make it safe — that log is part of the record.
- Cordon the area and photograph it **as found**, before anything is moved. Wide shot, mid shot, close-up, scale reference in frame.
- Note the exact time, the shift, the weather and who was present.

### Stage 2 — Hour 4–12: preserve evidence with a chain of custody

- Photograph the failed item, its nameplate, its serial number, its drum label and the test sheet that was current that morning.
- Quarantine the component. Tag it, bag it, log who took it and where it is stored — a sample that has sat in the back of a pickup for a month is not evidence.
- Collect the contemporaneous documents: inspection records, instrument calibration certificates, insulation-resistance sheets, permit to work, isolation certificate, delivery notes, site diary.
- Take signed witness statements **the same shift**, in the witness's own words, with time and location. A statement written two weeks later is worth a fraction of one written the same day.
- Copy, do not borrow. Originals stay in the project record.

### Stage 3 — Hour 12–24: notify in the form and time the contract requires

- Read the notice clause before writing anything: the time limit, the form, the recipient and the required content differ between contracts, and late notice is the single most common reason a good claim fails.
- Issue the notice in the contractual form (written, to the named recipient, with the reference), even if the cause and the cost are not yet known. Most contracts allow the notice first and the particulars later.
- Raise the NCR or incident report in the project system in parallel, so the quality record and the commercial record agree.
- Give a first quantification: what is stopped, what is delayed, what is at risk. Never leave the client to discover the impact from the monthly report.

### Stage 4 — Hour 24–48: quantify, allocate and protect

- Build the cost and time record from the same timeline: labour, plant, standing time, remobilisation, materials, testing, third-party and supervision cost — each line to a document.
- Fix the responsibility map: whose scope, whose specification, whose drawing revision, whose supply. Attach the revision that applied at the time, not the current one.
- Photograph and record the mitigation: what you did to reduce the impact. Unmitigated loss is the first thing an engineer will strip out of the claim.
- Set the follow-up calendar: further notices, sample testing, joint inspection, the date the full particulars are due.

> **The one rule.** If it is not written down within 48 hours, it did not happen.

---

## The ITP sample schema

`el-002-mv-lv-cable-itp-sample.json` holds the inspection rows of one work package as data. Each row is one inspection step, and each field is one column of the site sheet:

| Field | Meaning |
|---|---|
| `step` | Clause number of the Method Statement this inspection verifies (`6.4.1` is MS clause 6.4.1). This is what makes the MS and the ITP traceable in both directions |
| `stage` | Construction stage: A Pre-construction, B Material receipt, C Route preparation, D Pulling, E Dressing, F Testing, G Final |
| `activity` | The inspection or test to be performed |
| `acceptance_criteria` | A ready-to-use **default** value with its basis (IEC / IEEE / OEM). Where the project specification or the manufacturer is stricter, that value prevails and is entered in the remarks |
| `reference` | Governing standard or document |
| `frequency` | How often: every drum, every cable, every bend, each route, per system |
| `contractor` | Inspection status assigned to the contractor |
| `qaqc` | Inspection status assigned to QA/QC |
| `engineer` | Inspection status assigned to the client / engineer |
| `record_form` | The record the inspection is filed on |
| `hold_point` | `true` where any party holds the work (status H) |

**Inspection status codes**

| Code | Name | Effect on the work |
|---|---|---|
| **H** | Hold | Work does not proceed beyond this point without the engineer's attendance or written release |
| **W** | Witness | The engineer is notified and may attend; the activity proceeds on the notified schedule if he does not |
| **R** | Review | Record or certificate is submitted for review and acceptance after the activity |
| **S** | Surveillance | Contractor's own inspection; the engineer may sample at any time |
| **M** | Monitoring | Standing supervision, no formal record raised |

A workable ITP has at least one hold point per stage, and no stage where everything is a surveillance point — if nothing holds the work, the plan is not being used as a plan.

### Using the sample

1. Take the JSON or the CSV and replace `[PROJ]` with your project code.
2. Keep the step numbers. They are the link to the method statement; if you renumber, you owe the MS the same revision.
3. Replace the default acceptance values with your specification or OEM values where those are stricter, and say so in the remarks.
4. Do not delete a row because the activity is not in your scope — mark it **N/A** with the reason. A blank row is not a pass.

---

## Who this is for

The same document set is issued unchanged across sectors; only the project specification values and the project code change.

- **EPC & power plant** — combined cycle, thermal, desalination, substation and generator packages
- **Industrial plant** — process, refinery, petrochemical, steel, cement, manufacturing lines
- **Data center** — MV incoming, transformers, LV switchboards and busway, UPS and battery, earthing, EPMS
- **Commercial building & infrastructure** — high-rise, hospital, airport, rail and metro, tunnel, water
- **Solar PV & renewable energy** — collection cable and jointing, inverter and transformer stations, MV protection, array earthing
- **O&M / maintenance** — turnaround method statements, statutory inspection ITPs, isolation and permit records

## The full document sets

The samples here are free. The complete, editable sets are sold on Gumroad.

- **Free — 6-page PDF, Incidents & Claims summary**
  https://ajinajing.gumroad.com/l/epc-incidents-claims-free-summary
  The field checklist this repository summarises, in printable form.

- **EPC Plant Electrical Field Notes — 10 chapters, 172 pages (US$19)**
  https://ajinajing.gumroad.com/l/epc-plant-electrical-field-notes
  The site know-how behind the checklists: what goes wrong on an electrical site, why, and what the engineer in front of it does about it.

- **WP-002 MV / LV Power Cable Laying — sample pack (US$19, editable Word + Excel)**
  https://ajinajing.gumroad.com/l/el-002-mv-lv-power-cable-laying-sample-pack
  The full work package the sample schema here is taken from: `[PROJ]-EL-MS-002` method statement, `[PROJ]-EL-ITP-002` inspection & test plan (all 18 inspection rows, not the 10 published here), `[PROJ]-EL-RA-002` risk assessment, and the record forms — Word and Excel, rebrandable.

- **Electrical MS / ITP / RA Master Pack, 14 work packages / 42 documents (US$149 — launch offer US$99 with code `EARLY20`)**
  https://ajinajing.gumroad.com/l/electrical-ms-itp-ra-master-pack-vol2
  All fourteen work packages, interlocked on one numbering scheme, one step numbering and one record set, plus the master document register and the PDF manual. Individual licence; a team / corporate licence tier is available on the same page.

*Prices and offers are as published on Gumroad and may change there. Check the product page for the current price and licence terms.*

---

## Scope, accuracy and disclaimer

- **These are generic templates and field checklists, not project deliverables.** Nothing here is approved-for-construction, and nothing here has been reviewed against your contract, your specification or your authority's requirements.
- **Not legal, contractual or engineering advice.** Acceptance criteria, test voltages, times and tolerances are **default values** for a starting point only. Your contract, project specification, manufacturer's instructions, local code and the engineer's decision prevail in every case — and where they are stricter, they replace the default.
- **Not affiliated with, endorsed by or certified by IEC, ISO, IEEE or any other standards body.** Standards are referenced by number for identification only. Buy the standards from their publishers; do not use a citation here as a substitute for the clause.
- **No warranty.** The files are provided "as is", without warranty of any kind. Verify every value against the governing specification before it is used on a live system, and have the plan reviewed by the responsible engineer. Work on or near energised electrical equipment is dangerous; follow your permit-to-work, isolation and competent-person rules.
- **No personal or company data.** Project names, client names, contractor names and personal names have been removed or replaced with placeholders such as `[PROJ]` and `[Company Name]`. If you find anything that identifies a real person or organisation, please open an issue and it will be removed.

## Licence

The schema, the checklist text and the sample data in this repository are released under the **MIT Licence** — see [`LICENSE`](LICENSE). You may use, copy, modify and redistribute them, including commercially, provided the copyright notice is retained.

The commercial packs sold on Gumroad are **not** covered by the MIT licence and remain copyright of Selphoria. The exact scope of the licence, and the position on third-party standards, is set out in [`NOTICE`](NOTICE).

## Feedback

Corrections from engineers who have used the rows on site are the most valuable contribution this repository can get — a wrong acceptance value, a missing hold point, a step that does not survive contact with a real cable drum. Open an issue with the step number and the clause you are relying on.
