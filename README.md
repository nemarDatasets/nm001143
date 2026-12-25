# Sensorimotor gain compensation preserves human masticatory rhythm during transient somatosensory deprivation

BIDS EMG dataset: surface masseter EMG from 36 participants chewing gum under topical dental anaesthesia or placebo (within-session crossover). One BDF recording per participant, 43.2 hours in total (measured from the file headers), 1024 Hz, 5 channels per recording (4 EMG and 1 trigger).

## Source
Espinoza, Sebastian. "Sensorimotor gain compensation preserves human masticatory rhythm during transient somatosensory deprivation". Zenodo record 20601653, https://zenodo.org/records/20601653, DOI 10.5281/zenodo.20601653, licence CC-BY-4.0. Analysis code: https://github.com/sespinoza-cl/Pap2026-3-emg-ane. The associated paper had no DOI at the time of this deposit.

## Conversion notes
All 36 BDF files of the Zenodo record are included, with the upstream participant identifiers. The signal data are byte-identical to the Zenodo files. In 34 files the patient, recording and start date/time header fields were replaced with anonymous placeholders (`X`, 01.01.85); the files of sub-M2 and sub-PS1 are unchanged.

The BDF header prefiltering field states a low-pass of 208 Hz in 34 files and 512 Hz in the files of sub-M2 and sub-PS1. `task-chewing_channels.tsv` and `task-chewing_emg.json` keep the 512 Hz value given upstream.

## Upstream description
The text below is the README of the Zenodo record.

Masseter EMG under topical dental anaesthesia — within-session crossover.

BIDS version: 1.9.0
Modality: EMG (surface electromyography)
N subjects: 36 (identifiers M1-M7, PS1-PS15, S1-S14)
Final analysis sample: N=34 (M3 and M7 excluded by automated QC; see participants.tsv)

Contents
--------
One BDF file per participant with four raw masseter EMG channels (EXG5–EXG8) at
1024 Hz, plus a Status trigger channel. No filters applied to the exported data.

Channels
--------
  EXG5  Left masseter, positive pole   (monopolar, V, CMS/DRL reference)
  EXG6  Left masseter, negative pole
  EXG7  Right masseter, positive pole
  EXG8  Right masseter, negative pole
  Status  BioSemi trigger channel

Bipolar derivation (Left = EXG5-EXG6, Right = EXG7-EXG8) is computed in the
analysis scripts, not in these files.

Experimental design
-------------------
Within-session crossover: two chewing blocks (anaesthesia and placebo) in
counterbalanced order, separated by ~4 minutes. Each block: four 60-second
chewing bouts (B1-B4) with cognitive tasks (auditory oddball + verbal 2-back)
performed between bouts. See task-chewing_events.json for event code details.

Arm assignment (participants.tsv):
  R1 (n=18): anaesthesia block first (bouts 1-4 = ANE, 5-8 = PLA)
  R2 (n=18): placebo block first     (bouts 1-4 = PLA, 5-8 = ANE)

Recording system
----------------
BioSemi ActiveTwo, 1024 Hz, Ag/AgCl cup electrodes over masseter belly.
Original recording: 64-channel EEG + 8 external electrodes (EXG1-8).
Only masseter channels (EXG5-8) are included in this dataset.

Analysis code & paper
---------------------
https://github.com/sespinoza-cl/Pap2026-3-emg-ane

License
-------
Creative Commons Attribution 4.0 International (CC BY 4.0).
Please cite the associated paper when using these data (in submission at the time of the upstream release).

## Events
`sub-*/emg/*_events.tsv` hold the upstream event files: chewing bout onsets and offsets with the condition of each bout, and `rest_marker` rows for trigger codes 3-6. Column and code descriptions are in `task-chewing_events.json`.

## Ethics
The dataset author's analysis repository (https://github.com/sespinoza-cl/Pap2026-3-emg-ane, README, section "Ethics") states: "Data collected under ethics approval from the Ethics Committee, School of Dentistry, Universidad de Valparaíso (registration code POSTG-06-22), in accordance with the Declaration of Helsinki. All participants provided written informed consent. This secondary analysis falls within the scope of the original approval."

## Licence
CC-BY-4.0 (see `LICENSE`).
