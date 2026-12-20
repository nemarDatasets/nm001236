[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001236-blue)](https://doi.org/10.82901/nemar.nm001236)

# Raw data of the antisaccade task in patients with obsessive-compulsive disorder (EEG, eyetracking, vegetatics)

## Overview

Continuous 500 Hz 63-channel scalp electroencephalography (EEG) and two peripheral autonomic ("vegetatics") channels (`blood_pressure` finger pulse photoplethysmography and `GSR` electrodermal conductance) recorded from 31 right-handed adult patients with obsessive-compulsive disorder (`sub-OCD01` through `sub-OCD31`, ICD-10 F42; age range `18–39` years, mean `24.71` years, `11 M / 20 F`) performing an affective overlap antisaccade paradigm, converted from BrainVision ASCII export to binary `IEEE_FLOAT_32` BrainVision BIDS-EEG format from version-pinned Mendeley Data v1 (`10.17632/mvyd3bgjv7.1`; Khayrullina et al., 2024; Liaukovich et al., 2025).

## Scope and Participant Count Reconciliation

All 31 OCD participants with EEG recordings in Mendeley Data v1 (sub-OCD01 through sub-OCD31) are present in this BIDS dataset; one 32nd eye-tracking participant had no upstream EEG recording because EEG markers were not recorded, as documented in Liaukovich et al. (2025).

Upstream participant codes combined Cyrillic-transliterated initials with birth day/month digits and were replaced 1-to-1 by sequential pseudonymous labels (`sub-OCD01` through `sub-OCD31`) to protect participant privacy. Demographic and clinical assessment variables (`age`, `sex`, `ocd_subtype`, `ybocs_total`, `ybocs_obsession`, `ybocs_compulsion`, `stai_anxiety`, `bdi_depression`, `bis_impulsivity`) from the upstream participant metadata table are preserved in `participants.tsv` (reconciling two minor code-suffix typos across sheets while omitting raw participant codes). Upstream non-EEG ancillary files (`EYE1_OCD` trial-level saccade summary table exported from EyeLink Data Viewer, the demographic spreadsheet, the methods text document, and the R statistics script) were excluded during BIDS conversion so this repository contains strictly continuous electrophysiological recordings (`DatasetType = "raw"`). The companion healthy volunteer cohort from the same study is deposited separately at `10.17632/h8xrwrmttj.1`.

## Acquisition Details

- **Amplifier and Cap**: 64-channel `Brain Products actiCHamp Plus` amplifier with `Easycap actiCAP snap` Ag/AgCl active electrodes arranged according to the extended 10-10 system (`SamplingFrequency = 500 Hz`, `PowerLineFrequency = 50 Hz`, online monopolar `EEGReference = "FCz"`, online hardware filter `0.05–70 Hz`, electrode impedances `< 10 kOhm`). Because `FCz` served as the online reference electrode, 63 active scalp EEG channels (`Fp1`..`F2`, in `µV`) are stored alongside two vegetative channels (`blood_pressure` typed `PPG` from a `BP-BM-50` finger pulse sensor on the right index finger, and `GSR` typed `GSR` from `BP-BM-50` sensors on the right middle and ring fingers, both recorded in `µV`; `65` total channels).
- **Task Structure**: Two or three affective overlap antisaccade blocks of 100 trials each (60 neutral white-circle fixation trials, 20 positive IAPS picture trials, and 20 negative IAPS picture trials per block) were merged into one continuous file per participant upstream in BrainVision Analyzer 2.0 (`55697` total markers across the 31 recordings). In `28` of the 31 participants (`includes_eyes_open_closed_baseline = "yes"` in `participants.tsv`), the continuous file begins with two eyes-open / eyes-closed resting cycles (`S 6` / `S 7`) prior to the antisaccade blocks; `3` participants (`includes_eyes_open_closed_baseline = "no"`) contain only antisaccade task markers.

## Observed Trigger Codes in `*_events.tsv`

- `R 1` -> `participant_response_R1` (`n = 1840`): Participant response marker R 1
- `R 3` -> `participant_response_R3` (`n = 121`): Participant/block control response marker R 3
- `R 4` -> `participant_response_R4` (`n = 93`): Participant/block control response marker R 4
- `R 7` -> `participant_response_R7` (`n = 5`): Participant response marker R 7
- `S 1` -> `trial_start` (`n = 9200`): Antisaccade trial start marker
- `S 3` -> `experiment_control_S3` (`n = 6`): Auxiliary block/session control marker S 3
- `S 6` -> `eyes_open_onset` (`n = 56`): Start of eyes-open resting interval (~30 s; two open/close cycles)
- `S 7` -> `eyes_closed_onset` (`n = 56`): Start of eyes-closed resting interval (~30 s; two open/close cycles)
- `S 8` -> `resting_marker_S8` (`n = 3`): Auxiliary resting-period marker S 8
- `S 9` -> `resting_marker_S9` (`n = 2`): Auxiliary resting-period marker S 9
- `S 10` -> `antisaccade_target_neutral` (`n = 4845`): Neutral condition peripheral target onset (800 ms, primary saccade outcome)
- `S 11` -> `fixation_neutral` (`n = 5520`): Central neutral white-circle fixation stimulus onset (700-1500 ms)
- `S 12` -> `overlap_neutral` (`n = 5520`): 200 ms overlap of neutral central circle and peripheral square
- `S 13` -> `antisaccade_cue_neutral_13` (`n = 334`): Neutral condition peripheral target onset recoded S 13
- `S 14` -> `feedback_window_neutral` (`n = 5520`): Post-target response/feedback window onset (neutral trial)
- `S 15` -> `black_screen_neutral_or_block_end` (`n = 5610`): 1000 ms inter-trial black screen onset (neutral) or resting block end
- `S 16` -> `neutral_marker_S16` (`n = 35`): Auxiliary neutral trial marker S 16
- `S 17` -> `antisaccade_cue_neutral_17` (`n = 341`): Neutral condition peripheral target onset recoded S 17
- `S 20` -> `antisaccade_target_positive` (`n = 1600`): Positive IAPS condition peripheral target onset (800 ms, primary saccade outcome)
- `S 21` -> `fixation_positive` (`n = 1840`): Central positive IAPS fixation picture onset (700-1500 ms)
- `S 22` -> `overlap_positive` (`n = 1840`): 200 ms overlap of positive IAPS picture and peripheral square
- `S 23` -> `antisaccade_cue_positive_23` (`n = 99`): Positive condition peripheral target onset recoded S 23
- `S 24` -> `feedback_window_positive` (`n = 1840`): Post-target response/feedback window onset (positive trial)
- `S 25` -> `black_screen_positive` (`n = 1840`): 1000 ms inter-trial black screen onset (positive trial)
- `S 27` -> `antisaccade_cue_positive_27` (`n = 141`): Positive condition peripheral target onset recoded S 27
- `S 30` -> `antisaccade_target_negative` (`n = 1478`): Negative IAPS condition peripheral target onset (800 ms, primary saccade outcome)
- `S 31` -> `fixation_negative` (`n = 1876`): Central negative IAPS fixation picture onset (700-1500 ms)
- `S 33` -> `antisaccade_cue_negative_33` (`n = 161`): Negative condition peripheral target onset recoded S 33
- `S 34` -> `feedback_window_negative` (`n = 1840`): Post-target response/feedback window onset (negative trial)
- `S 35` -> `black_screen_negative` (`n = 1834`): 1000 ms inter-trial black screen onset (negative trial)
- `S 37` -> `antisaccade_cue_negative_37` (`n = 201`): Negative condition peripheral target onset recoded S 37

## Ethics and Source Provenance

- **Ethics Approval** (`10.1016/j.ijpsycho.2024.112475`, Section 2.1): "The study was carried out in accordance with The Code of Ethics of the World Medical Association (Declaration of Helsinki) for experiments involving humans, and the Ethical committee of the Institute of Higher Nervous Activity and Neurophysiology of the Russian Academy of Sciences (IHNA & NPh RAS) approved the research protocols (№1 from 25.02.2021). Before the study, all participants provided written informed consent."
- **Source Dataset (version-pinned)**: https://data.mendeley.com/datasets/mvyd3bgjv7/1 (`10.17632/mvyd3bgjv7.1`, `CC-BY-4.0`)
- **Companion Publications**: https://doi.org/10.1016/j.ijpsycho.2024.112475 and https://doi.org/10.1016/j.ijpsycho.2023.08.009

## Derivatives

- `derivatives/neuralreport/`: Automated quality-control summary (`report.html` self-contained inline SVG, `summary.json`, `dataset_description.json`, `README.md`; 0 external image assets) generated by `nemar-digest neural-report` (`NeuralReport`).

