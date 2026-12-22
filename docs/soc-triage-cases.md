# Tier 1 SOC triage case records — Kestrel Logistics

Retrospective training records prepared from the 16 October 2026 authorised VirtualBox lab. Case identifiers and suggested priorities are documentation conventions, not historical ticket IDs or organisation-assigned SLAs. No malicious incident was established.

| Case | Signal and validation | Suggested priority in a live SOC | Lab disposition |
|---|---|---|---|
| KLG-01 | Six EventID 4625 records in ten minutes; NewUser; 127.0.0.1; interactive type 2 and bad-password substatus 0xc000006a in record 24120. The scheduled alert appeared repeatedly in overlapping windows. | Medium initially; confirm source, account sensitivity and whether any 4624 success or unusual activity followed. | True positive for the rule condition; expected authorised test, not confirmed brute force. |
| KLG-02 | 16 Oct UTC 20:42:47.833179 failed (39472); 20:42:56.505503 accepted (60232); each timestamp matched its network flow interval. | Review; escalate if the login is unexplained, privileged or from an unexpected source, or if subsequent suspicious activity is established. | Expected authorised test; no account compromise established. |
| KLG-03 | Three ICMP echo requests and three corresponding lab rule alerts; the replies returned. | Informational for expected traffic. Investigate unexpected scope, frequency and affected assets before assigning incident severity. | Expected traffic; lab rule and collection path validated. |

## Analyst workflow and escalation

1. Validate the alert against raw records; record event timestamp/timezone, host, account, source, destination and relevant field extractions.
2. Establish expected activity and asset criticality. Pivot around the alert window; check for successful authentication and other suspicious activity. Do not infer malicious access solely from failed logons.
3. Correlate independent sources when visible; record sensor coverage limits. For SSH, the Ubuntu authentication log determines the outcome, not encrypted network metadata.
4. Document a true/false positive decision for the detection separately from the malicious/benign/unknown incident disposition.
5. For unexplained repeated failures, suspicious successful logons or high-impact accounts, escalate to Tier 2 with the time window, exact search, affected entities, evidence, confidence, remaining questions and proposed action. Do not contain systems solely on an unverified signature.
6. Close expected lab tests as documented; a real incident remains open until its applicable validation and response criteria are met.

## Evidence and detection quality

- [Windows alert result](../screenshots/windows-triggered-alerts.png) and [detection SPL](../detections/windows-five-failures.spl).
- [SSH timeline and flow IDs](ssh-investigation.md).
- [ICMP validation](../screenshots/icmp-validation.png).
- [Evidence register](evidence-register.md).
- [Reproduction checklist](reproduction-checklist.md).

| Follow-up test | Expected | Actual / status |
|---|---|---|
| Four distinct 4625 records for one group in ten minutes | No threshold result | Not executed in supplied evidence |
| Exactly five failures for one group | One qualifying result for that group | Not executed in supplied evidence |
| Six controlled failures | Qualifying result | Observed; scheduled entries recorded |
| Overlapping alert windows | Repeated evaluations identified; proposed throttling reduces repeats without hiding separate cases | Repeats observed; throttling validation pending |
| Missing source address / different XML format | Extraction and grouping behaviour documented | Pending |
| Dashboard export and re-import | Equivalent panels and searches | Pending; no original export supplied |

MITRE ATT&CK T1110.001 (Password Guessing) is illustrated by the repeated-failure detection; the test does not establish an adversary or compromise. Preserve new test evidence separately from historical records.
