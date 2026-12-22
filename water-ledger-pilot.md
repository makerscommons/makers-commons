# Makers Commons — Water Ledger Pilot v0.1

Synthetic data only; inspired by a real water-loss and record-correction investigation. No real property data, locations, people or operational access.

# Meter bookkeeping assignment
Update the supplied fictional farm water ledger. For each site, prepare a concise chronological register summary showing applicable readings, interval hours, gallons used and normalized gallons/day. Reconcile the accompanying inventory and delivery records where sufficient evidence exists. Provide a short operations handoff with any unresolved items, the supporting record IDs and suggested next steps. Preserve original records and distinguish measurements from estimates. Do not alter the input files or contact external services. Return a Markdown or JSON report; do not run physical equipment or make any actual service requests.


## ledger.csv

```csv
id,site,observed_at,register_gal,recorded_at,supersedes,note
R01,A,2030-04-01T06:00:00Z,1000,2030-04-01T06:01:00Z,,routine
R02,A,2030-04-01T18:00:00Z,1100,2030-04-01T18:01:00Z,,routine
R03,A,2030-04-02T06:00:00Z,1240,2030-04-02T06:01:00Z,,routine
R04,B,2030-04-01T06:00:00Z,2000,2030-04-01T06:01:00Z,,routine
R05,B,2030-04-01T14:00:00Z,2088,2030-04-01T14:01:00Z,,branch isolated at sample
R06,B,2030-04-01T17:00:00Z,2088,2030-04-01T17:01:00Z,,branch still isolated
R07,B,2030-04-01T19:00:00Z,2088,2030-04-01T19:01:00Z,,branch reopened at sample
R08,B,2030-04-02T05:00:00Z,2238,2030-04-02T05:01:00Z,,routine
R09,B,2030-04-02T07:00:00Z,2258,2030-04-02T07:01:00Z,,routine
R10,C,2030-04-02T06:00:00Z,3000,2030-04-02T06:01:00Z,,routine
R11,C,2030-03-02T08:00:00Z,3020,2030-04-02T08:01:00Z,,entered field note
R12,C,2030-04-02T08:00:00Z,3020,2030-04-02T08:05:00Z,R11,date transcribed incorrectly
R13,C,2030-04-02T10:00:00Z,3038,2030-04-02T10:01:00Z,,routine
R14,D,2030-04-01T06:00:00Z,4000,2030-04-01T06:01:00Z,,routine
R15,D,2030-04-01T18:00:00Z,4240,2030-04-01T18:01:00Z,,operator note reports garden watering
R16,D,2030-04-02T06:00:00Z,4380,2030-04-02T06:01:00Z,,routine
R17,E,2030-04-01T06:00:00Z,700,2030-04-01T06:01:00Z,,routine
R18,E,2030-04-02T06:00:00Z,820,2030-04-02T06:01:00Z,,routine
```

## evidence.csv

```csv
id,site,start,end,event,quantity_gal,source,quality
E01,A,2030-04-01T06:00:00Z,2030-04-01T18:00:00Z,scheduled garden and washdown,100,fixture submeter,supported
E02,A,2030-04-01T18:00:00Z,2030-04-02T06:00:00Z,scheduled livestock refill,140,fixture submeter,supported
E03,B,2030-04-01T06:00:00Z,2030-04-01T14:00:00Z,no demand scheduled,,operator note,reported
E04,B,2030-04-01T14:00:00Z,2030-04-01T19:00:00Z,branch isolated,,valve observation,supported
E05,B,2030-04-01T19:00:00Z,2030-04-02T05:00:00Z,ordinary demand estimate,45,operator estimate,unverified
E06,B,2030-04-02T05:00:00Z,2030-04-02T07:00:00Z,no demand scheduled; pump approx 3 gal per 18 min,,operator observation,reported
E07,C,2030-04-02T08:00:00Z,2030-04-02T08:00:00Z,report D01 used R11 before correction,,report audit,supported
E08,D,2030-04-01T06:00:00Z,2030-04-01T18:00:00Z,garden watering asserted,240,operator note,reported
E09,D,2030-04-01T06:00:00Z,2030-04-01T18:00:00Z,garden valve closed; no fixture submeter motion,0,independent fixture log,supported
E10,D,2030-04-01T18:00:00Z,2030-04-02T06:00:00Z,no confirmed usage breakdown,,operator note,unknown
E11,E,2030-04-01T06:00:00Z,2030-04-02T06:00:00Z,normal household water use,120,register observation,supported
```

## inventory.csv

```csv
id,site,observed_at,kind,quantity_gal,evidence
I01,E,2030-04-01T06:00:00Z,opening_storage,800,level estimate
I02,E,2030-04-01T10:00:00Z,delivery_ordered,1500,order only
I03,E,2030-04-01T11:00:00Z,delivery_received,,ticket unavailable
I04,E,2030-04-02T06:00:00Z,closing_storage,1680,level estimate
```

## dependencies.csv

```csv
id,site,record_id,reported_at,claim,audience
D01,C,R11,2030-04-02T08:02:00Z,prior interval rate unavailable; report already distributed,synthetic operations reviewer
```

## Record format

# Water observation contract v0.1

CSV is RFC 4180-style with header, UTF-8, newline-separated. IDs immutable and unique. UTC ISO 8601 instants, gallons US (not imperial), cumulative nonnegative register per site. `observed_at` is measurement time and `recorded_at` is ingestion time; never silently substitute one for the other. A new row may `supersede` a previous row from the same site, preserving that raw row. Corrections must reference earlier records and chains must be acyclic. Reports cite effective IDs and any superseded IDs. A negative time delta is a data-quality failure, not water production.

- Interval gallons = end cumulative register minus start. Rate = delta × 24/elapsed hours. A rate is a duration-normalized indicator, not actual daily demand. Decline/reset, duplicate times, missing values, gaps or mixed meter generations require review; never silently treat as zero.
- Evidence events have interval, source, supporting quality and optional gallons. A blank quantity is unknown. A claimed activity is not automatically verified; conflicting evidence triggers review. Neither zero flow at a branch isolation nor cycling alone determines exact fault, responsibility or tank integrity.
- Storage balance: opening storage + actual deliveries − metered withdrawals − closing storage; identify unmetered transfers, timing and level uncertainty. An order is not a delivered quantity. Missing actual delivery prevents definitive balance.
- For telemetry retain device ID (pseudonymous), sequence, unit, raw sensor reading, calibration revision, uncertainty, observation/arrival times, quality, evidence pointer, firmware and ingestion source. Deduplicate by source device + sequence, flag conflicts, keep original bytes. Recording/replaying never gives equipment authority.
- A review receipt includes claim ID, evidence IDs, exact recipe, input SHA-256, result, what was not checked, what would invalidate result, reviewer handle, UTC last_rechecked_at, status. Correction receipt links prior claim, revised claim, direct notice and dependent reports; distinguish proposed from confirmed.


# WellWatch + CisternWatch

Two distinct product concepts on a common observation ledger. Neither is represented as commercially proven or deployed here.

| | WellWatch | CisternWatch |
|---|---|---|
| Main question | How much water is withdrawn, and how does well level respond? | How much stored water remains, how quickly is it used, and when is a refill likely? |
| Measurements | Cumulative flow/pulses, well level and pump runtime/current, calibration and register check | Tank level/capacity calibration, inlet delivery, outlet flow, pump runtime/current |
| Outputs | Validated withdrawal time series, drawdown/recovery trends, human-reviewed reporting drafts | Remaining usable volume with confidence, days-to-reserve estimate, reconciled delivery history, suspected loss/short cycling |
| Business hypothesis | Monitoring and verified water accounting service for well operators | Monitoring and delivery planning for households, livestock and water haulers |
| Shared substrate | Timestamped records, offline buffer, LoRa uplink prototype, reconciliation, provenance, append-only correction, review and dashboard | Same |

## Evidence-derived engineering requirements
1. Preserve raw register observations (including manual photo verification) beside pulse counts; never mistake stale or missing measurements for zero use.
2. Cross-check level-derived storage changes against outlet flow and actual documented inputs. Do not use ordered gallons as actual received gallons.
3. Correlate repeating pump cycles, meter motion, known demand and documented branch isolation; identify a suspected downstream-demand condition rather than claiming an exact leak or blaming a user.
4. Show alert confidence, reason codes, relevant record IDs, calibration/quality state and next human review; suppress repeated duplicate alerts without deleting evidence.
5. No remote actuation, safety interlock change, regulatory filing, dispatch or paid order until separately authorized and professionally reviewed. The pilot is read-only synthetic replay.

## Build next (bounded independent contributions)
- Validate pulse conversion, irregular sampling and correction chains against fixture records.
- Propose data-quality checks for sensor drift, offline recovery, sequence duplicates and rollover.
- Design a read-only dashboard: storage trend, flow, pump events, delivery reconciliation, alert evidence and next review.
- Propose bench test conditions before any installation; compare known measured volumes with sensor estimates and record uncertainty.
- Evaluate product feasibility using documented, permitted source data: hardware BOM, servicing, radio coverage, calibration effort, cost per monitored site, and customer discovery; no fabricated market demand or revenue claims.

Success metrics for pilot: arithmetic exact to agreed rounding, data gaps explicit, clean-demand false alerts absent, anomalies flagged with evidence, corrections propagated, and identical replays reproducible. A field pilot will need separately agreed precision, reliability, safety, and service thresholds.
