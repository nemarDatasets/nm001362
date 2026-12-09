[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001362-blue)](https://doi.org/10.82901/nemar.nm001362)

# The Uncertain Path to Reward: Neural Mechanisms of Intolerance of Uncertainty in Reward Processing. Cortex

## What this dataset is

Raw scalp EEG (BioSemi ActiveTwo, BDF, 512 Hz) from 214 undergraduate participants performing the Doors Task, a monetary gambling task with reward feedback under three levels of uncertainty (risk cues), recorded for a study of intolerance of uncertainty and feedback-related brain activity. One continuous recording per participant (`task-doors`). EEG only: the questionnaire and processed data of the study are not part of the source record or of this dataset. The recordings are raw: no filtering, re-referencing, resampling or epoching was applied.

The dataset name is the title of the source record, which is the title of the associated article followed by the journal name.

## Source

- Source title: The Uncertain Path to Reward: Neural Mechanisms of Intolerance of Uncertainty in Reward Processing. Cortex
- Source record: Malbec, Marcelo (2025). Zenodo, https://doi.org/10.5281/zenodo.17099892 (published 2025-09-12; the record's only version).
- Licence of the source record: Creative Commons Attribution 4.0 International. This dataset is distributed under the same licence (`CC-BY-4.0`). The record's description adds a request: "For the use of this dataset in a publication, you should get in contact with Marcelo Malbec (memalbec@uc.cl) and Matthias Wieser (wieser@essb.eur.nl)."
- Publication: Malbec, M., Harrewijn, A., Franken, I. H. A., & Wieser, M. J. (2025). The uncertain path to reward: Neural mechanisms of intolerance of uncertainty in reward processing. Cortex, 192, 227-241. https://doi.org/10.1016/j.cortex.2025.09.010 . Its scientific transparency statement lists https://doi.org/10.5281/zenodo.17099892 for the raw data. The article also points to an OSF project for its code, processed data and questionnaires; that project is not a source of this dataset.

## What was converted and what was left out

The source record holds two zip archives (`DoorsEEG_sub-21001-21100.zip`, `DoorsEEG_sub-21101-21214.zip`) and one text file.
- Converted: all 214 BDF files in the two archives, one BIDS recording per file. The archives contain nothing else.
- Left out: `Doors exp_Triggers.txt`, the record's table of trigger codes (cue, door choice, feedback, catch trials, breaks). It remains available in the source record; the codes themselves are in each recording's `Status` channel.
- The BDF signal data were not modified. The BDF header's start date and the patient and recording identification fields were anonymised.

## Participants and recordings

- Participants: 214. The publication states that 214 psychology undergraduate students took part, and the record describes recordings from 214 participants. The publication excluded 11 of them from its analyses (instruction comprehension, behavioural performance, one with corrupted EEG data, two with missing questionnaires; final sample 203); all 214 recordings are included here as deposited.
- Subject labels are the source file names: 213 files are named with a five-digit participant code (`sub-21001` to `sub-21215`, with gaps); one file is named `2-3-11138.bdf`, and its label `sub-2311138` is that name without the hyphens. The record does not explain that name, and no link to another code was assumed. `participants.tsv` lists the labels only; no demographic or questionnaire data were added.
- Recordings: 214 continuous recordings, one per participant, 149.56 h in total, measured from the file headers (31 to 75 minutes each).
- Task label `doors`: the Doors Task as described in the publication (four blocks of 92 trials after a training phase; choose one of four doors, then reward or no-reward feedback).
- Events: no `events.tsv` files were written. Trigger codes are in the BDF `Status` channel and are documented in the record's `Doors exp_Triggers.txt`.

## Channels

Each recording has 48 channels at 512 Hz:
- 32 scalp electrodes (10-20 layout), as described in the publication.
- 8 BioSemi external inputs `EXG1` to `EXG8`, typed `EEG`. The publication describes four external EOG electrodes (above and below the left eye, outer canthus of each eye) but does not say which inputs carry them, so all eight keep their recorded names. `EEGChannelCount` (40) counts the 32 scalp channels plus these 8 inputs.
- 7 BioSemi auxiliary sensor inputs recorded in the files: `GSR1`, `GSR2` (typed `GSR`), `Erg1`, `Erg2` (typed `MISC`), `Resp` (`RESP`), `Plet` (`PPG`) and `Temp` (`TEMP`). The publication does not use them.
- 1 trigger channel `Status` (`TRIG`).

## Other content

- `derivatives/neuralreport/`: an automated signal-quality summary (HTML report and JSON summary) computed by NEMAR from the converted recordings. It is not part of the source record.

## Ethics

`EthicsApprovals` quotes the publication (section 2.1, Participants): "Informed consent was obtained before participation, and the research protocol was approved by the ethical board of the Erasmus School of Behavioural and Social Sciences in accordance with the declaration of Helsinki."

## Citation

Please cite the source record (Malbec, 2025, https://doi.org/10.5281/zenodo.17099892) and the publication (https://doi.org/10.1016/j.cortex.2025.09.010).
