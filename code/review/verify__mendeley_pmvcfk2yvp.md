VERIFY: RESOLVED
Verifier: lane 7 code A, 2026-11-05T07:08Z. STATE gated_ok (fb-l7a-a1-0638), snapshot fc1fc6c232 (commit fc1fc6c). Tree R6/work/mendeley_pmvcfk2yvp/bids; config trial_type_map (convert.py fix_length_unit: stim names mapped before writing).
P1-1 RESOLVED trial_type over all 35 events.tsv files is only 1..8 (counts 1:186 2:183 3:102 4:305 5:320 6:643 7:324 8:308; no condition_<k>); gate events 2371 = 2371; README Events note says files without Homer condition names are mapped to the trigger number.
P1-2 RESOLVED unchanged (triggers.txt meanings in README).

--- previous ---
VERIFY: UNRESOLVED
P1-1 UNRESOLVED events.tsv trial_type still uses two spellings for the same trigger across subjects: `1`..`8` (e.g. `6` 292 rows) and `condition_1`..`condition_8` (e.g. `condition_6` 351 rows) over the 35 files (snapshot 9e7e522ee7). Only the README events_note (line 53) documents the equivalence; no trial_type map exists in the converter (readers.py:118 still emits condition_{k+1} when CondNames are missing; no map key in convert.py/dataset_text.py). Fix (converter): in readers.py Homer path, when CondNames are absent fall back to str(k+1) whenever another file of the dataset uses numeric CondNames, or add a config key `trial_type_map` ({"condition_1":"1",...} or code -> label, e.g. 4 -> "solo_cue") applied after reading; re-convert and re-gate.
P1-2 RESOLVED README line 53 gives the triggers.txt meanings for codes 1-8 (incl. -1 = disabled in Homer); line 24 names triggers.txt as not converted.

Gate: STATE gated_ok, GATE_OK, 35 subjects = subjects_expected, roundtrip 35/35 exact, events 2371/2371, validator 0 errors, privacy 0 findings.
