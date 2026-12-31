[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000783-blue)](https://doi.org/10.82901/nemar.nm000783)

# Joint attention in toddlers and pre-schoolers with ASD: fNIRS data

BIDS-NIRS (BIDS 1.10, SNIRF 1.1) conversion of the public functional near-infrared spectroscopy (fNIRS) dataset released by Alessandra Piatti on Mendeley Data (`https://doi.org/10.17632/pmvcfk2yvp.1`, Version 1).

## Upstream source and citation

- **Source title**: "Joint attention in toddlers and pre-schoolers with ASD: fNIRS data"
- **Pinned versioned DOI & URL**: `10.17632/pmvcfk2yvp.1` (Version `1`, https://data.mendeley.com/datasets/pmvcfk2yvp/1)
- **Creators (DataCite)**: Alessandra Piatti
- **License**: CC-BY-4.0 (`https://creativecommons.org/licenses/by/4.0/`)
- **Companion publication**: Piatti, A., Van der Paelt, S., Warreyn, P., & Roeyers, H. (2024). *Neural correlates of response to joint attention in 2-to-5-year-olds in relation to ASD and social-communicative abilities: An fNIRS and behavioral study*. *Autism Research*, 17(6), 1106-1125. https://doi.org/10.1002/aur.3149

## At a glance

- **Modality & data state**: Raw continuous-wave fNIRS (`DatasetType: "raw"`, SNIRF `dataType` 1 amplitude converted from Homer `.nirs` `d` matrices at 760 and 850 nm)
- **Participants**: 35 toddlers and preschoolers aged 2 through 4 years, as stated in the abstract of the paper's preprint (https://doi.org/10.2139/ssrn.4113672) (`18` ASD: `sub-asd01`..`sub-asd18`; `17` typically developing comparison children: `sub-td01`..`sub-td17`), matching Mendeley Data v1 and Piatti et al. (2024)
- **Recordings & duration**: 35 SNIRF recordings (1 `task-jointattention` run per participant), 5.2270 hours total (35 unique SHA-256 checksums)
- **Sampling rate & channels**: 3.90625 Hz; 84 `NIRSCWAMPLITUDE` channels per recording (42 source-detector pairs across 16 sources and 17 detectors x 2 wavelengths: 760 and 850 nm)
- **Device and coverage** (Piatti et al., 2024): NIRScout (NIRx, Germany); probe covering bilateral frontal, temporal, parietal and part of the occipital areas, with optodes at standard positions of the international 10-10 system
- **Derivatives included**: `derivatives/neuralreport/` (4-file NeuralReport QC summary)

## Conversion and scope (converted vs. omitted)

### Converted into BIDS
- All 35 raw Homer `.nirs` recordings (`asd01.nirs`..`asd18.nirs`, `td01.nirs`..`td17.nirs`) were converted to SNIRF 1.1 (`sub-asd01`..`sub-asd18`, `sub-td01`..`sub-td17`): raw continuous-wave intensity `d` -> `dataTimeSeries` (`dataType` 1), `t` -> `time`, `SD.MeasList` -> `measurementList`, `SD.Lambda` (760, 850 nm) -> `wavelengths`, 2-D layout coordinates `SD.SrcPos`/`DetPos` -> `optodes.tsv` (`z = n/a`), and stimulus onset vectors `s` -> `*_events.tsv`.
- `/nirs/metaDataTags/MeasurementDate` and `MeasurementTime` are set to `"unknown"` in every SNIRF file.

### Omitted from this BIDS repository
- The upstream release has 43 files. The 35 `.nirs` recordings are included here in converted form only; the original `.nirs` files are not shipped.
- The other 8 upstream files are not shipped: two MATLAB result files with preprocessed or group data (`preprocessed_fieldtrip.mat`, `groupResults.mat`), three MATLAB scripts, the Homer configuration `fNIRSpaper.cfg`, the FieldTrip layout `aleNIRS.lay`, and `triggers.txt` (its code definitions are given under Events).
- The Homer `procResult` processing output stored inside the `.nirs` files is not converted.
- All of these files are available from the Mendeley Data record cited above.

## Participants

- `participants.tsv` contains 35 rows (`participant_id` and `group`: `asd` for the 18 children with a confirmed or working diagnosis of autism spectrum disorder, `td` for the 17 typically developing comparison children), matching the 35 participants reported in Piatti et al. (2024).

## Events

- 2,371 stimulus events across 35 `*_events.tsv` files (`duration` is `n/a` because Homer `s` stores onset impulses only; `value = -1` marks stimuli disabled during upstream Homer manual trial screening).
- Trigger code definitions from upstream `triggers.txt` (`trial_type` `1`-`8` in `task-jointattention_events.json`):
  - `1`: Experimenter selects solo attention condition (setup marker; no stimulus change for participant)
  - `2`: Experimenter selects response-to-joint-attention (RJA) condition (setup marker)
  - `3`: Experimenter resumes session after a break (setup marker)
  - `4`: Solo attention cue (computer sound introducing silent cartoon excerpt)
  - `5`: Response-to-joint-attention (RJA) cue (live experimenter gaze/gaze-shift cue)
  - `6`: Static baseline screen
  - `7`: Solo attention silent cartoon video excerpt
  - `8`: Response-to-joint-attention (RJA) silent cartoon video excerpt

## Licence and ethics

- **License**: `CC-BY-4.0` (DataCite rights for `10.17632/pmvcfk2yvp.1`; embargo ended `2023-05-04`; full text in `LICENSE`).
- **Ethics approval** (two verbatim quotes from Piatti et al., *Autism Research*, 2024, https://doi.org/10.1002/aur.3149):
  - Methods, participants: "The testing protocol was approved by the local Ethical Committee, and parents or guardians provided informed consent in accordance with the Declaration of Helsinki."
  - Ethics Statement: "The study protocol was approved at Ghent University by the Ethische Commissie Psychologie en Pedagogische Wetenschappen, approval code: 2016/85."

## Quality control (NeuralReport)

- `derivatives/neuralreport/` provides the 4-file NeuralReport QC package (`dataset_description.json`, `README.md`, `summary.json`, `report.html`) computed over all 35 participants / 35 recordings (5.2270 hours, 0 corrupt/NaN/flatline recordings).

## Directory layout

- `dataset_description.json`, `README`, `CHANGES`, `LICENSE`, `participants.tsv`, `participants.json`, `task-jointattention_events.json`: BIDS root metadata, task event sidecars, and official `CC-BY-4.0` license text.
- `sub-asd01/` .. `sub-asd18/` (`18` ASD folders) and `sub-td01/` .. `sub-td17/` (`17` TD folders; `35` participant folders total, `sub-*/nirs/`): `35` `*_nirs.snirf` recordings (`84` channels at `3.91` Hz) and BIDS sidecars.
- `derivatives/neuralreport/`: automated quality-control derivative (`README.md`, `dataset_description.json`, `report.html`, `summary.json`).
- `code/`: BIDS conversion and curation scripts. To re-run `code/conversion/run.sh`, first download the Mendeley Data release into the input folder named in that script; the release files are not part of this repository.

## Known data properties

- Two recordings contain intensity samples at or below zero: `sub-asd02` (5 samples in 2 of 84 channels) and `sub-asd12` (206 samples in 20 of 84 channels). They are kept unchanged. Handle them before converting intensity to optical density, because the logarithm is undefined there.

## Optode layout

- `*_optodes.tsv` lists 16 sources (`S*`) and 17 detectors (`D*`) with the flat 2-D layout coordinates stored in the source files (`x`, `y`; `z` and template coordinates are `n/a`). They are layout coordinates, not anatomical positions.
