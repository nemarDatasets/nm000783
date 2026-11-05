# Review packet: mendeley_pmvcfk2yvp

- cid: mendeley:pmvcfk2yvp | family: homer_nirs | census format: nirs | device: unknown | licence: CC-BY-4.0 | census hours 5.23 | census participants unknown
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/mendeley_pmvcfk2yvp/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/fc1fc6c232/scripts/fnirs_bids (commit fc1fc6c232)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/fc1fc6c232/scripts/fnirs_bids/configs/mendeley_pmvcfk2yvp.json

## Gate report
```json
{
 "id": "mendeley_pmvcfk2yvp",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 1052,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 735,
   "warning:JSON_KEY_RECOMMENDED": 316,
   "warning:TOO_FEW_AUTHORS": 1
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 35,
  "ok": 35,
  "data_exact": 35,
  "n_times_ok": 35,
  "time_equal": 35,
  "mne_ok": 35
 },
 "events": {
  "expected": 2371,
  "tsv": 2371,
  "src_stim_rows": 2371,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 216,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 216,
 "bytes": 58672159,
 "subjects": 35,
 "hours": 5.227,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format nirs; formats seen {'nirs': 35, 'duplicates_by_fingerprint': 0, 'added_from_listing': 0, 'listing_copies': 0}; selected 35; ok 35; fail 0; subjects 35 (census measured unknown); hours 5.227; subject rules {'auto:folder': 35}
- errors: 0
- first and last recordings (of 35):
  - {"bids": "sub-asd01/nirs/sub-asd01_task-jointattention_nirs.snirf", "n_times_src": 1615, "n_times_out": 1615, "n_ch_src": 84, "data_exact": true, "time_equal": true, "events_src": 61, "events_tsv": 61, "events_from": "reader_stim", "fs": 3.90625, "duration_s": 413.44, "pos_dim": 2, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted", "procResult (processed output) in the source is not converted", "stimulus names mapped to one spelling per trigger code (dataset config trial_type_map)"], "types": {"NIRSCWAMPLITUDE": 84}}
  - {"bids": "sub-asd02/nirs/sub-asd02_task-jointattention_nirs.snirf", "n_times_src": 1567, "n_times_out": 1567, "n_ch_src": 84, "data_exact": true, "time_equal": true, "events_src": 51, "events_tsv": 51, "events_from": "reader_stim", "fs": 3.90625, "duration_s": 401.152, "pos_dim": 2, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted", "procResult (processed output) in the source is not converted", "stimulus names mapped to one spelling per trigger code (dataset config trial_type_map)"], "types": {"NIRSCWAMPLITUDE": 84}}
  - {"bids": "sub-asd03/nirs/sub-asd03_task-jointattention_nirs.snirf", "n_times_src": 2357, "n_times_out": 2357, "n_ch_src": 84, "data_exact": true, "time_equal": true, "events_src": 78, "events_tsv": 78, "events_from": "reader_stim", "fs": 3.90625, "duration_s": 603.392, "pos_dim": 2, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted", "procResult (processed output) in the source is not converted", "stimulus names mapped to one spelling per trigger code (dataset config trial_type_map)"], "types": {"NIRSCWAMPLITUDE": 84}}
  - {"bids": "sub-td16/nirs/sub-td16_task-jointattention_nirs.snirf", "n_times_src": 2007, "n_times_out": 2007, "n_ch_src": 84, "data_exact": true, "time_equal": true, "events_src": 62, "events_tsv": 62, "events_from": "reader_stim", "fs": 3.90625, "duration_s": 513.792, "pos_dim": 2, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted", "procResult (processed output) in the source is not converted", "stimulus names mapped to one spelling per trigger code (dataset config trial_type_map)"], "types": {"NIRSCWAMPLITUDE": 84}}
  - {"bids": "sub-td17/nirs/sub-td17_task-jointattention_nirs.snirf", "n_times_src": 1100, "n_times_out": 1100, "n_ch_src": 84, "data_exact": true, "time_equal": true, "events_src": 36, "events_tsv": 36, "events_from": "reader_stim", "fs": 3.90625, "duration_s": 281.6, "pos_dim": 2, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted", "procResult (processed output) in the source is not converted", "stimulus names mapped to one spelling per trigger code (dataset config trial_type_map)"], "types": {"NIRSCWAMPLITUDE": 84}}
- aggregates over recordings: {'data_exact': 35, 'time_equal': 35, 'mne_ok': 35, 'optodes_differ_from_first_run': 0, 'pos_dim_2': 35, 'events_from_reader_stim': 35}

## Tree (top level + first subject; tree total 216 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-asd01
- sub-asd02
- sub-asd03
- sub-asd04
- sub-asd05
- sub-asd06
- sub-asd07
- sub-asd08
- sub-asd09
- sub-asd10
- sub-asd11
- sub-asd12
- sub-asd13
- sub-asd14
- sub-asd15
- sub-asd16
- sub-asd17
- sub-asd18
- sub-td01
- sub-td02

## dataset_description.json
```
{
  "Name": "Joint attention in toddlers and pre-schoolers with ASD: fNIRS data",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Alessandra Piatti"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.17632/pmvcfk2yvp",
    "https://data.mendeley.com/datasets/pmvcfk2yvp"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "fc1fc6c232",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.17632/pmvcfk2yvp",
      "URL": "https://data.mendeley.com/datasets/pmvcfk2yvp"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release (see SourceDatasets)."
}

```
## participants.tsv
```
participant_id	group
sub-asd01	asd
sub-asd02	asd
sub-asd03	asd
sub-asd04	asd
sub-asd05	asd
sub-asd06	asd
sub-asd07	asd
sub-asd08	asd
sub-asd09	asd
sub-asd10	asd
sub-asd11	asd
sub-asd12	asd
sub-asd13	asd
sub-asd14	asd
sub-asd15	asd
sub-asd16	asd
sub-asd17	asd
sub-asd18	asd
sub-td01	td
sub-td02	td
sub-td03	td
sub-td04	td
sub-td05	td
sub-td06	td
sub-td07	td
sub-td08	td
sub-td09	td
sub-td10	td
sub-td11	td
sub-td12	td
sub-td13	td
sub-td14	td
sub-td15	td
sub-td16	td
sub-td17	td

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  },
  "group": {
    "Description": "Group as given in the source"
  }
}

```
## README
```
# Joint attention in toddlers and pre-schoolers with ASD: fNIRS data

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

The hypothesis was tested that children with autism spectrum disorder (ASD) would show atypical activation during response to joint attention in a live task. For each child, fNIRS data were collected while they watched silent excerpts from a cartoon (the object of joint attention) which were [...]

## Source

- Repository: mendeley (mendeley:pmvcfk2yvp)
- Dataset DOI: https://doi.org/10.17632/pmvcfk2yvp
- URL: https://data.mendeley.com/datasets/pmvcfk2yvp
- Creators (repository metadata): Alessandra Piatti
- Publication year: 2023
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/)
- Candidate paper (census link possible, not confirmed): doi:10.2139/ssrn.4113672 (Neural Correlates of Response to Joint Attention in Toddlers and Pre-Schoolers with Asd, and Their Relation to Social-Communicative Abilities: An Fnirs and Behavioural Study)

## Contents of this copy

- Recordings converted: 35 of 35 selected (nirs files in the release); subjects: 35; total duration: 5.227 h.
- fNIRS recording files found by the census, by format: {'nirs': 35}. Only the nirs files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'m': 3, 'mat': 2, 'lay': 1, 'cfg': 1}. They stay available from the source repository.
- Not converted: triggers.txt (trigger code definitions, summarised under Events), preprocessed_fieldtrip.mat and groupResults.mat (processed / group results), aleNIRS.lay and fNIRSpaper.cfg (FieldTrip layout and config) and the MATLAB analysis scripts. They stay available from the source repository.
- Tasks (BIDS task labels): jointattention.
- Wavelengths (census, nm): 760; 850.
- Signal type (census): Hb concentration (Homer procResult/dc); raw CW intensity (Homer .nirs d).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 2940}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 35 converted subjects. Columns group come from the source participants.tsv or the recording file headers (35 subjects).
- group is the file-name prefix of the release: asd = child with autism spectrum disorder, td = comparison child (typically developing, read from the prefix and the study description).
- Census value, population: clinical: asd, autism (source: metadata text).

## Conversion

- Homer .nirs files (MATLAB) were written to SNIRF 1.1: raw intensity `d` -> dataTimeSeries (dataType 1), `t` -> time, SD.MeasList -> measurementList, SD.Lambda -> wavelengths, SD.SrcPos/DetPos -> probe positions when non-zero, `s` onsets -> stim groups (CondNames when present). Durations are not stored in Homer `s`, so events.tsv duration is n/a.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 35 of 35 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: Homer .nirs MATLAB v5; aux channels in the source (.nirs aux) are not converted; procResult (processed output) in the source is not converted; stimulus names mapped to one spelling per trigger code (dataset config trial_type_map).

## Optode positions

- The source files store a flat 2-D probe layout (z = 0 or 2-D arrays only). optodes.tsv gives x, y of that layout with z n/a; these are layout coordinates, not anatomical positions.
- Census position class: (c) 2D layout only.

## Events

- 2371 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- Trigger codes, from the release file triggers.txt: 1 = experimenter selects solo condition, 2 = experimenter selects RJA condition, 3 = experimenter resumes after a break (1-3: nothing happens for the participant), 4 = solo cue, 5 = RJA cue, 6 = static baseline, 7 = solo video, 8 = RJA video. trial_type is the trigger number 1..8 in every file (source files without Homer condition names, where the reader would say condition_<k>, are mapped to <k>). value -1 marks stimuli disabled in Homer in the source file.
- Condition labels found by the census (in the release files; not necessarily in events.tsv): 1; 2; 3; 4; 5; 6; 7; 8.

## Known gaps

- no associated paper identified.


```
## sample sub-asd01/nirs/sub-asd01_task-jointattention_nirs.json
```
{
  "TaskName": "jointattention",
  "SamplingFrequency": 3.90625,
  "NIRSChannelCount": 84,
  "NIRSSourceOptodeCount": 16,
  "NIRSDetectorOptodeCount": 17,
  "RecordingDuration": 413.44,
  "RecordingType": "continuous"
}

```
## sample sub-asd01/nirs/sub-asd01_task-jointattention_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 760	NIRSCWAMPLITUDE	S1	D1	760.0	n/a	good
S1_D2 760	NIRSCWAMPLITUDE	S1	D2	760.0	n/a	good
S2_D1 760	NIRSCWAMPLITUDE	S2	D1	760.0	n/a	good
S2_D3 760	NIRSCWAMPLITUDE	S2	D3	760.0	n/a	good
S3_D1 760	NIRSCWAMPLITUDE	S3	D1	760.0	n/a	good
S3_D2 760	NIRSCWAMPLITUDE	S3	D2	760.0	n/a	good
S3_D3 760	NIRSCWAMPLITUDE	S3	D3	760.0	n/a	good
S3_D5 760	NIRSCWAMPLITUDE	S3	D5	760.0	n/a	good
S4_D2 760	NIRSCWAMPLITUDE	S4	D2	760.0	n/a	good
S4_D4 760	NIRSCWAMPLITUDE	S4	D4	760.0	n/a	good
S4_D5 760	NIRSCWAMPLITUDE	S4	D5	760.0	n/a	good
S5_D3 760	NIRSCWAMPLITUDE	S5	D3	760.0	n/a	good
S5_D5 760	NIRSCWAMPLITUDE	S5	D5	760.0	n/a	good
S5_D6 760	NIRSCWAMPLITUDE	S5	D6	760.0	n/a	good
S6_D7 760	NIRSCWAMPLITUDE	S6	D7	760.0	n/a	good
S6_D8 760	NIRSCWAMPLITUDE	S6	D8	760.0	n/a	good
S7_D7 760	NIRSCWAMPLITUDE	S7	D7	760.0	n/a	good
S7_D8 760	NIRSCWAMPLITUDE	S7	D8	760.0	n/a	good
S7_D9 760	NIRSCWAMPLITUDE	S7	D9	760.0	n/a	good
S7_D10 760	NIRSCWAMPLITUDE	S7	D10	760.0	n/a	good
S8_D8 760	NIRSCWAMPLITUDE	S8	D8	760.0	n/a	good
S8_D10 760	NIRSCWAMPLITUDE	S8	D10	760.0	n/a	good
S9_D9 760	NIRSCWAMPLITUDE	S9	D9	760.0	n/a	good
S9_D10 760	NIRSCWAMPLITUDE	S9	D10	760.0	n/a	good
S9_D11 760	NIRSCWAMPLITUDE	S9	D11	760.0	n/a	good
S10_D10 760	NIRSCWAMPLITUDE	S10	D10	760.0	n/a	good
S11_D10 760	NIRSCWAMPLITUDE	S11	D10	760.0	n/a	good
S11_D11 760	NIRSCWAMPLITUDE	S11	D11	760.0	n/a	good
S12_D12 760	NIRSCWAMPLITUDE	S12	D12	760.0	n/a	good
S12_D13 760	NIRSCWAMPLITUDE	S12	D13	760.0	n/a	good
S13_
```
## sample sub-asd01/nirs/sub-asd01_task-jointattention_events.tsv
```
onset	duration	trial_type	value
17.664	n/a	3	1.0
17.664	n/a	6	1.0
18.944	n/a	1	1.0
27.392	n/a	5	1.0
29.952	n/a	7	1.0
51.2	n/a	3	1.0
51.456	n/a	6	1.0
52.736	n/a	2	1.0
59.904	n/a	2	1.0
60.416	n/a	4	1.0
64.0	n/a	8	1.0
77.056	n/a	6	1.0
86.016	n/a	4	1.0
89.856	n/a	8	1.0
102.144	n/a	6	1.0
105.728	n/a	1	1.0
111.616	n/a	5	1.0
114.176	n/a	7	1.0
125.952	n/a	6	1.0
135.424	n/a	5	1.0
138.496	n/a	7	1.0
151.04	n/a	6	1.0
153.856	n/a	2	1.0
160.256	n/a	4	1.0
163.84	n/a	8	1.0
176.64	n/a	6	1.0
179.2	n/a	2	1.0
185.856	n/a	4	1.0
189.44	n/a	8	1.0
201.472	n/a	6	1.0
204.8	n/a	1	1.0
210.944	n/a	5	1.0
213.76	n/a	7	1.0
226.304	n/a	6	1.0
235.52	n/a	5	1.0
238.848	n/a	7	1.0
251.648	n/a	6	1.0
254.208	n/a	2	1.0
260.352	n/a	4	1.0
264.448	n/a	8	1.0
275.712	n/a	6	1.0
279.04	n/a	1	1.0
285.44	n/a	5	1.0
288.512	n/a	7	1.0
302.848	n/a	3	1.0
302.848	n/a	6	1.0
303.872	n/a	1	1.0
312.32	n/a	5	1.0
315.136	n/a	7	1.0
326.656	n/a	6	1.0
328.96	n/a	2	1.0
335.616	n/a	4	1.0
339.2	n/a	8	1.0
352.0	n/a	6	1.0
360.96	n/a	4	1.0
364.288	n/a	8	1.0
375.808	n/a	6	1.0
382.208	n/a	1	1.0
385.28	n/a	5	1.0
388.096	n/a	7	1.0
399.36	n/a	6	1.0

```
## sample sub-asd01/nirs/sub-asd01_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	-0.150069	0.75445	n/a	n/a	n/a	n/a
S2	source	0.150069	0.75445	n/a	n/a	n/a	n/a
S3	source	0.0	0.576923	n/a	n/a	n/a	n/a
S4	source	-0.150326	0.392822	n/a	n/a	n/a	n/a
S5	source	0.150326	0.392822	n/a	n/a	n/a	n/a
S6	source	-0.769231	0.0	n/a	n/a	n/a	n/a
S7	source	-0.540436	-0.2423	n/a	n/a	n/a	n/a
S8	source	-0.543928	-0.543928	n/a	n/a	n/a	n/a
S9	source	-0.296077	-0.418716	n/a	n/a	n/a	n/a
S10	source	-0.348957	-0.565281	n/a	n/a	n/a	n/a
S11	source	-0.24415	-0.516749	n/a	n/a	n/a	n/a
S12	source	0.576923	0.0	n/a	n/a	n/a	n/a
S13	source	0.710677	-0.294372	n/a	n/a	n/a	n/a
S14	source	0.36292	-0.212593	n/a	n/a	n/a	n/a
S15	source	0.43094	-0.466446	n/a	n/a	n/a	n/a
S16	source	0.150326	-0.392822	n/a	n/a	n/a	n/a
D1	detector	0.0	0.769231	n/a	n/a	n/a	n/a
D2	detector	-0.178501	0.609441	n/a	n/a	n/a	n/a
D3	detector	0.178501	0.609441	n/a	n/a	n/a	n/a
D4	detector	-0.296077	0.418716	n/a	n/a	n/a	n/a
D5	detector	0.0	0.384615	n/a	n/a	n/a	n/a
D6	detector	0.296077	0.418716	n/a	n/a	n/a	n/a
D7	detector	-0.576923	0.0	n/a	n/a	n/a	n/a
D8	detector	-0.710677	-0.294372	n/a	n/a	n/a	n/a
D9	detector	-0.36292	-0.212593	n/a	n/a	n/a	n/a
D10	detector	-0.43094	-0.466446	n/a	n/a	n/a	n/a
D11	detector	-0.150326	-0.392822	n/a	n/a	n/a	n/a
D12	detector	0.769231	0.0	n/a	n/a	n/a	n/a
D13	detector	0.540436	-0.2423	n/a	n/a	n/a	n/a
D14	detector	0.543928	-0.543928	n/a	n/a	n/a	n/a
D15	detector	0.296077	-0.418716	n/a	n/a	n/a	n/a
D16	detector	0.348957	-0.565281	n/a	n/a	n/a	n/a
D17	detecto
```
## sample sub-asd01/nirs/sub-asd01_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "Only a flat 2-D probe layout (x, y; z absent or 0) is stored in the source file; z is n/a. These are layout coordinates, not anatomical positions, so no unit is given."
}

```
