[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001143-blue)](https://doi.org/10.82901/nemar.nm001143)

# Sensorimotor gain compensation preserves human masticatory rhythm during transient somatosensory deprivation

Raw surface masseter EMG from 36 participants during gum chewing under topical dental anaesthesia and placebo. Each participant has one continuous BioSemi ActiveTwo BDF recording at 1024 Hz with four EMG channels and one Status trigger channel. The recordings total 43.2064 hours. The BDF Annotations field carries timing information and is separate from the five signal channels.

## Source

Espinoza, Sebastian. “Sensorimotor gain compensation preserves human masticatory rhythm during transient somatosensory deprivation”. Zenodo record 20601653, https://zenodo.org/records/20601653, DOI 10.5281/zenodo.20601653. The dataset is licensed under CC-BY-4.0. Please cite the dataset and associated paper when using these data. The record lists the paper as in submission.

## Scope and conversion

This release includes all 36 BDF recordings and all 36 event tables from Zenodo, including the two recordings excluded from the main analysis. The original acquisition also included EEG and other external electrodes. The Zenodo export contains only the four masseter poles and the trigger signal. The author's [analysis scripts](https://github.com/sespinoza-cl/Pap2026-3-emg-ane) and derived bipolar signals are outside this release. The analysis repository describes processed bipolar signals in NPZ files. The pinned Zenodo record contains BDF recordings with separate electrode poles and no NPZ files.

The signal samples are unchanged. In 34 files the conversion replaced patient, recording and start date/time fields with anonymous placeholders. The other two files already used placeholders. All 36 headers now give 01.01.85 at 00.00.00.

The upstream channel table and README label EXG5–EXG8 in volts (V). All 36 BDF headers specify microvolts (`uV`) for all four EMG channels. The channel tables here use `uV` to match the physical calibration in the files. No samples were rescaled.

The upstream metadata lists a single 512 Hz low-pass setting. The shared `task-chewing_channels.tsv` uses the 208 Hz value reported in 34 BDF headers. The channel tables for sub-M2 and sub-PS1 override that value with the 512 Hz reported in their headers. The low_cutoff column gives 0 Hz for DC coupling, matching the 0.0 Hz high-pass field in all headers. These values describe the header prefilter fields. No filtering was applied during conversion.

## Chewing protocol

Adapted from the Zenodo README with units corrected against the BDF headers.

The task label `chewing` denotes rhythmic gum chewing. Each participant completed two blocks in a counterbalanced crossover, with four 60-second bouts per block and cognitive tasks (auditory oddball and verbal 2-back) between bouts. In arm R1 (18 participants), anaesthesia (ANE) preceded placebo (PLA). Arm R2 (18 participants) followed the reverse order. The `qc_included` column in `participants.tsv` identifies the 34 participants included in the main analysis.

Ag/AgCl cup electrodes recorded the left (EXG5 positive, EXG6 negative) and right (EXG7 positive, EXG8 negative) masseter poles with the BioSemi CMS/DRL reference system. The analysis scripts derive bipolar signals by subtracting EXG6 from EXG5 and EXG8 from EXG7.

## Channel quality

Eleven of the 144 EMG channels are marked `bad` in recording-specific `channels.tsv` files. We measured how often each channel sat at the amplifier rail (absolute value of at least 250,000 µV, with observed plateaus near ±259,000 µV). A channel is `bad` if at least 20% of the samples in any chewing bout are railed. The Zenodo channel table lists every channel as `good`. The table below covers every channel with railed samples during a chewing bout.

| Recording | Channel | Railed samples | Status |
|---|---|---|---|
| sub-S3, sub-S6, sub-PS7, sub-PS15 | EXG6 and EXG8 | Over 99.99% of the recording | bad |
| sub-M7 | EXG8 | Over 99.99% of the recording | bad |
| sub-PS12 | EXG7 | 8.0% of the recording, 37–70% of every bout | bad |
| sub-S12 | EXG6 | 25.2% of the recording, up to 98% of placebo bouts, none in anaesthesia bouts | bad |
| sub-M3 | EXG8 | 3.1% of the recording, at most 7.4% of a bout | good |
| sub-S8 | EXG8 | 0.1% of the recording, at most 2.4% of a bout | good |

The nine channels railed for over 99.99% of samples contain no usable EMG. Their 70–200 Hz amplitude during chewing is about 0.2 µV RMS, compared with a median of 64 µV across the other channels. In these recordings, subtracting EXG6 from EXG5 or EXG8 from EXG7 does not give a true bipolar signal. The result follows the positive pole alone, measured against CMS/DRL. In sub-S3, sub-S6, sub-PS7 and sub-PS15 this affects both sides, and in sub-M7 the right side only.

The author excluded sub-M3 and sub-M7 from the main analysis. The other seven recordings in the table have `qc_included` set to `yes`, so check channel status as well as `qc_included` when selecting data. The status rule covers railing only and does not assess other artefacts.

## Events

The BDF Annotations channel stores only the elapsed time at the start of each one-second data record. Across all 36 files, the 155,543 records contain no free-text annotations or event labels. Use the Status channel for triggers and the accompanying event tables for task labels. The event tables retain the Zenodo timing, event codes and trial types. This conversion adds labels to the offset rows and normalizes line endings to LF.

To recover an event code from the recording, round `onset × 1024` to the nearest sample index, counting from zero. Read the signed 24-bit Status sample at that index, apply the linear calibration from the Status channel’s digital and physical ranges, then round to the nearest integer. This reproduces all 720 table codes. The Status physical maximum differs across files (65790 in 34 recordings and 254 in two), so use each file’s own header. The tables describe selected task markers and omit other Status transitions.

Each of the 36 event tables has eight pairs of chewing markers and four rest markers. In the Zenodo tables, only the onset of each bout carries its number and condition. For each of the 288 bouts, we copied both labels from the `chewing_bout` onset (code 1) to the immediately following `chewing_bout_end` offset (code 2). The two rows now share a `bout_index` (1–8 within the recording) and a `condition` (ANE or PLA). Only the four `rest_marker` rows (codes 3–6) use `n/a` for both fields.

The onset rows give a nominal duration of 60 seconds. For trigger-based timing, use the corresponding offset row. Across the 288 bouts, the elapsed times calculated from the event tables range from 59.9941 to 60.0147 seconds. See `task-chewing_events.json` for the column definitions.

## Ethics
The dataset author's analysis repository (https://github.com/sespinoza-cl/Pap2026-3-emg-ane/blob/ee38e9ae46e8d77755ceba5c117ebb765fc290df/README.md, section "Ethics") states: "Data collected under ethics approval from the Ethics Committee, School of Dentistry, Universidad de Valparaíso (registration code POSTG-06-22), in accordance with the Declaration of Helsinki. All participants provided written informed consent. This secondary analysis falls within the scope of the original approval."

## Licence
CC-BY-4.0 (see `LICENSE`).
