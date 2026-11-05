VERDICT: FIX

# QA review: mendeley_pmvcfk2yvp (Mendeley "Joint attention in toddlers and pre-schoolers with ASD: fNIRS data"), converter 4efc8a880f, no config

## Summary
The release has 35 flat Homer files (`asd01..asd18.nirs`, `td01..td17.nirs`), one per child, plus `triggers.txt`,
which defines the 8 trigger codes. Signal conversion is correct: 35/35 exact, 84 channels = 42 pairs x 760/850 nm,
fs 3.90625 Hz, subjects = file codes. The events are not consistent. The same trigger code is called `1`..`8` in the 16
files that have Homer CondNames, and `condition_1`..`condition_8` in the 19 that do not. The README does not give the
code meanings that the release documents. The ASD/TD group is in the file names but not in participants.tsv.

## Findings

### P1-1 trial_type for the same trigger differs between subjects (`3` vs `condition_3`)
- Evidence: over all events.tsv, trial_type `1`..`8` occurs in the 16 files that the census lists with CondNames
  `['1'..'8']` (td09, td14, td12, asd18, ...), and `condition_1`..`condition_8` in the other 19 (e.g. sub-asd01,
  first rows `condition_3`, `condition_6`, `condition_1`). readers.py:118 uses CondNames[k] when present, otherwise
  `condition_{k+1}`. In this release CondNames[k] == str(k+1) in every file that has it, so both spellings are the same
  Homer column. A group analysis by trial_type splits each condition in two.
- Fix (code, see NEEDS_CODE): a config map from source stim name / column index to a trial_type, applied to both
  spellings. Until then, `events_note` (proposed config) states the equivalence and the code meanings.

### P1-2 Trigger meanings documented in the release are missing from the README
- Evidence: the release file `triggers.txt` (root) defines 1 = experimenter selects solo condition, 2 = experimenter
  selects RJA condition, 3 = experimenter resumes after break, 4 = solo cue, 5 = RJA cue, 6 = static baseline,
  7 = solo video, 8 = RJA video. README "Events" lists only "Condition labels found by the census: 1; ...; 8". The
  "Other files" line (dataset_text.py:234 drops `txt`) does not mention triggers.txt. Codes 1-3 are experimenter
  bookkeeping marks, not stimuli for the participant. A user without this file cannot interpret any event.
- Fix (config): `events_note` with the mapping, quoted from triggers.txt. `not_converted_note` naming triggers.txt.

### P2-3 Group (ASD / typically developing) not in participants.tsv
- Evidence: file names `asd01..asd18` (18) and `td01..td17` (17). The source description compares children with
  ASD against controls. participants.tsv has participant_id only.
- Fix (config): `group_regex` `^(asd|td)\d+\.nirs$` gives participants.tsv `group` = asd / td, plus a
  `participants_note` that td = typically developing, as the file prefix (inferred from the study description; label
  it as such). Tested on the 35 census paths: 18 asd, 17 td, no unmatched path. Set `subjects_expected` 35 (census
  participants unknown).

### P2-4 Homer disabled marks (value -1) not explained
- Evidence: 68 rows have value `-1.0`, spread over all codes (e.g. 6x `1`, 13x `7`, 6x `condition_5`). Homer's
  negative s value = stimulus excluded in Homer.
- Fix (config): sentence in `events_note` (included below).

### P2-5 Task label `unknown` although the paradigm is stated
- Evidence: gate warning; the source description describes a live response-to-joint-attention task with cartoon
  excerpts; the trigger file names solo / RJA conditions.
- Fix (config): `task` `jointattention`. It is supported by the repository description and triggers.txt.

### P3-6 README "Known gaps: no associated paper identified" next to a candidate paper
- Evidence: Source lists a candidate (SSRN preprint, census link not confirmed); Known gaps says none identified.
  This is not false, because the link is unconfirmed, but it reads as a contradiction.
- Fix: none required. Could say "paper link not confirmed".

## Checks performed
- BRIEF + addenda, packet, convert.py (selection, auto:folder labels, group_regex, participants), readers.py Homer
  stim naming (lines 100-121), dataset_text.py other-files filter and events text, list of config keys read by code.
- Census record: 35 paths, distinct fingerprints, CondNames per file (16 with '1'..'8', 19 none); release listing;
  read triggers.txt.
- All events.tsv: counts per (trial_type, value). The total 2371 equals the gate count.
- Sample sidecars, channels.tsv (wavelength 760/850), optodes 2-D layout with z n/a, coordsystem Other/n/a (consistent
  with the census position class c).
- Privacy: labels are the release file codes (group prefix + number); forbidden_tokens empty; no names in README.
- Proposed group_regex tested on the 35 census paths.

## Not covered
- The paper (SSRN candidate) for ages/sex: no network read.
- Content of preprocessed_fieldtrip.mat / groupResults.mat (derivatives, listed as not converted).
- MNE/mne_bids load check (coordinator).

## NEEDS_CODE
- readers.py:118 (Homer) and the event writer: config key (e.g. `trial_type_map`: {"1": "solo_select", ...,
  "condition_1": "solo_select", ...}), or a rule that uses `str(k+1)` as the fallback name when no file in the
  dataset has CondNames other than column numbers. Either way the same column gets one trial_type in all files.
  Proposed names from triggers.txt: 1 experimenter_solo_select, 2 experimenter_rja_select, 3 experimenter_resume,
  4 solo_cue, 5 rja_cue, 6 static_baseline, 7 solo_video, 8 rja_video. SNIRF stim names may stay as in the source.

## PROPOSED_CONFIG
```json
{
  "task": "jointattention",
  "group_regex": "^(asd|td)\\d+\\.nirs$",
  "subjects_expected": 35,
  "subjects_evidence": "35 Homer files, one per child: asd01..asd18 and td01..td17 (release file names); all fingerprints distinct.",
  "participants_note": [
    "group is the file-name prefix of the release: asd = child with autism spectrum disorder, td = comparison child (typically developing, read from the prefix and the study description)."
  ],
  "events_note": "Trigger codes, from the release file triggers.txt: 1 = experimenter selects solo condition, 2 = experimenter selects RJA condition, 3 = experimenter resumes after a break (1-3: nothing happens for the participant), 4 = solo cue, 5 = RJA cue, 6 = static baseline, 7 = solo video, 8 = RJA video. Files with Homer condition names call them 1..8, files without call them condition_1..condition_8; the same number is the same trigger. value -1 marks stimuli disabled in Homer in the source file.",
  "not_converted_note": "Not converted: triggers.txt (trigger code definitions, summarised under Events), preprocessed_fieldtrip.mat and groupResults.mat (processed / group results), aleNIRS.lay and fNIRSpaper.cfg (FieldTrip layout and config) and the MATLAB analysis scripts. They stay available from the source repository."
}
```
