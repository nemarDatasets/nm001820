[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001820-blue)](https://doi.org/10.82901/nemar.nm001820)

# Individual EEG profiling of attention deficits in left spatial neglect: A pilot study

This raw EEG dataset contains 28 BrainVision recordings from 15 participants performing a spatial cueing task. It covers all complete recordings in the authors’ archive, a subset of the 18 participants described in the paper.

## Scope

The study included six participants per group. The archive provides complete recordings for 6 healthy controls, 4 patients with left spatial neglect and 5 patients without neglect. Both patient groups had right brain damage. The group prefixes distinguish people whose numbers overlap across cohorts. Repeated files within a group and participant number belong to one participant.

Of 29 signal files, 29 headers and 29 marker files, 28 matched sets are included. One signal lacks a matching header and markers. A header and marker pair names a different, absent signal. These three files were excluded because their relationship cannot be established. In one complete control set the header omitted the group prefix from the signal filename. The matching marker file identifies the signal by its full name. The BIDS headers and markers point to the renamed files.

## Task and events

`task-spatialCueing` denotes the central cueing task. Participants pressed a button for lateral targets and withheld responses on catch trials. Run numbers follow the source recording suffixes, with run 01 for single unsuffixed files. They index files, not experimental days. Several segments can occur within a file, and multiple files can share a day. The four sessions in the protocol cannot be assigned one-to-one to the files.

Event tables preserve stimulus codes without spaces and mark each new segment. The archive provides no key linking individual codes to trial conditions. Onsets use the first sample as zero and durations reflect marker widths, not stimulus display times.

## Acquisition

Every recording has 64 channels at 250 Hz, comprising 62 EEG and 2 EOG channels according to the header labels. Channel order and names follow each file. The authors describe a Brain Vision system from Brain Products, a 10–10 montage and a left mastoid (M1) online scalp reference. They report a 0.01–60 Hz amplifier band-pass and 50 Hz notch. Recorder setup comments instead list a 10 s low-cutoff time constant, a 1000 Hz high cutoff and notch off. The effective filter settings remain uncertain.

The conversion preserves the 16-bit samples at the acquired 250 Hz and the 0.1 µV resolution. The paper’s offline average reference, epoching and ocular correction are analysis steps and were not applied during conversion.

## Ethics

The study paper, section 2.1, states “Patients and controls gave their informed consent for participating in the study that the Institutional Ethical Committee approved of the Fondazione Santa Lucia IRCCS (Rome, Italy).”

## Privacy

The 2021 paper raised participant privacy concerns about data sharing. The authors subsequently released the archive openly on Zenodo in 2022. This conversion removes acquisition timestamps and free-text recorder comments, uses dataset-specific participant labels and retains cohort membership without individual clinical histories.

## Source

Stefano Lasaponara, Marianna D'Onofrio, Mario Pinto, Marilena Aiello, Michele Pellegrino, Gabriele Scozia, Marzia De Lucia, Fabrizio Doricchi (2022). Individual EEG profiling of attention deficits in left spatial neglect: A pilot study. Zenodo, release 1. https://zenodo.org/records/6223150 (DOI 10.5281/zenodo.6223150).

Study paper — https://doi.org/10.1016/j.neulet.2021.136097

The data are licensed under CC BY 4.0 (CC-BY-4.0). See LICENSE. The BIDS organization, event tables and metadata document the changes to the source release.
