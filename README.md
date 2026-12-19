[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001479-blue)](https://doi.org/10.82901/nemar.nm001479)

# Replication Data for: Parenting Experience Facilitates Couple’s Brain-to-Brain Synchrony

fNIRS hyperscanning of co-parenting couples hearing infant and adult vocalisations jointly or apart (Azhari et al. 2020).

[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.1038%2Fs41598--020--63596--2-blue)](https://doi.org/10.1038/s41598-020-63596-2)

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

## Original description (repository metadata, shortened)

Co-parenting is the collaborative effort between adults to coordinate their caregiving behaviours to respond to their child's needs and to the environment. While extensive investigation has been conducted to uncover the link between child signals and parental brain responses, little has been [...]


## Citation and contact

Esposito, Gianluca, Azhari, Atiqah. "Replication Data for: Parenting Experience Facilitates Couple’s Brain-to-Brain Synchrony". https://doi.org/10.21979/N9/KF1JOG. This deposit is a preserving BIDS structure BIDS conversion of that release.

## Source

- Repository: dataverse (dataverse:10.21979/n9/kf1jog)
- Dataset DOI: https://doi.org/10.21979/n9/kf1jog
- URL: https://doi.org/10.21979/N9/KF1JOG
- Creators (repository metadata): Esposito, Gianluca; Azhari, Atiqah
- Publication year: 2019
- Licence stated by the source: CC-BY-NC-4.0 (https://creativecommons.org/licenses/by-nc/4.0/legalcode)
- Associated paper: doi:10.1038/s41598-020-63596-2 (Physical presence of spouse enhances brain-to-brain synchrony in co-parenting couples) [paper link (confirmed, repo;reverse;title)]


## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC-BY-NC-4.0, matching the CC-BY-NC-4.0 license declared on DR-NTU record 10.21979/n9/kf1jog.
- Ethics approvals recorded in dataset_description.json: All experimental protocols were approved by the ethics committee of the Psychology Programme of Nanyang Technological University, Singapore..


## At a glance

- 46 participant(s); 91 SNIRF recording(s); task(s): sounds; device (sidecar): NIRx NIRSport; sampling 7.8125 Hz (conversion is preserving BIDS structure; details in Conversion below).

## Contents of this copy

- Recordings converted: 91 of 91 selected (nirs files in the release); subjects: 46; total duration: 16.257 h.
- fNIRS recording files found by the census, by format: {'nirs': 91, 'nirx': 87}. Only the nirs files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'mat': 1152, 'dat': 774, 'evt': 192, 'csv': 110, 'avg': 96, 'hdr': 96, 'inf': 96, 'set': 96, 'tpl': 96, 'wl1': 96, 'wl2': 96, 'nosatflags_wl1': 52, 'nosatflags_wl2': 52, 'wav': 6, 'r': 1}. They stay available from the source repository.
- Not converted: NIRx raw files (.wl1/.wl2/.hdr/.evt/.set/.inf/.tpl/.avg; same recordings as the .nirs files except those listed under Known gaps), NIRSLab outputs (probeInfo/nirsInfo .mat, exportdata, Conditions, nirsSPM Hb and SPM beta files), stimulus audio files, ParentExp_Database.csv and ParentExp_Script.R.
- Tasks (BIDS task labels): sounds.
- Device (census): NIRx.
- Wavelengths (census, nm): 760; 850.
- Signal type (census): raw CW intensity (Homer .nirs d); raw CW intensity (NIRx .wl1/.wl2).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 3640}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 46 converted subjects. Columns group come from the source participants.tsv or the recording file headers (46 subjects).
- Participants are couples: sub-SSCnnF and sub-SSCnnM are the two members of couple SSCnn (column group = folder letter F or M). The source README states 'Subject 1 = Father, Subject 2 = Mother' without mapping these to the folder letters.
- Paper values (doi:10.1038/s41598-020-63596-2): final sample of 24 couples (10 primiparous, 14 multiparous); age of the youngest child mean 17.28 months (SD 9.43, range 2-39 months). No per-person age or sex table is in the release; ParentExp_Database.csv has per-couple child age, other children and response ratio.
- Census value, population: Healthy (source: paper (gold)).

## Conversion

- Homer .nirs files (MATLAB) were written to SNIRF 1.1: raw intensity `d` -> dataTimeSeries (dataType 1), `t` -> time, SD.MeasList -> measurementList, SD.Lambda -> wavelengths, SD.SrcPos/DetPos -> probe positions when non-zero, `s` onsets -> stim groups (CondNames when present). Durations are not stored in Homer `s`, so events.tsv duration is n/a.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 91 of 91 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Notes from the readers: Homer .nirs MATLAB v5; aux channels in the source (.nirs aux) are not converted.

## Optode positions

- Positions stored in the source files were kept as they are (dimensions seen: [3]). The coordinate frame is not stated in the files, so coordsystem.json says Other.
- Census position class: (a) MNI / template 3D.

## Events

- 3458 events over all runs, one events.tsv per run with events; trial_type is the NIRx .hdr marker code of the event in the source recording (marker_1 to marker_8); the columns marker_code and s_column give the code and the column of the Homer stimulus matrix.
- acq-C = Together condition (source folder SSCnnC); recordings without acq = Separate condition. The release does not state the mapping of marker codes to the sound stimuli.

## Known gaps

- couple SSC12 (2 participants) has only NIRx raw files and no Homer .nirs, so it is not converted.
- the Separate-condition recording of participant SSC18M exists only as NIRx raw and is not converted.
- some source raw-intensity samples are NaN and are kept as NaN.

## Source data, code and quality checks (version 1.0.0)

- code/processing/: one-command fNIRS processing (`python code/processing/fnirs_pipeline.py --config code/processing/config.py`), see code/processing/README.
- code/qc/: unit check OK; channel layout CONSISTENT, 16 outlier recordings.

## Paper and verification

- Paper: Atiqah Azhari (first author) (2020). Physical presence of spouse enhances brain-to-brain synchrony in co-parenting couples. Scientific Reports. https://doi.org/10.1038/s41598-020-63596-2
- Association with this dataset: confirmed (data statement: data, scripts and materials at DR-NTU 10.21979/N9/KF1JOG (record titled 'Replication Data for: Parenting Experience Facilitates Couple's Brain-t [...]; N: 27 couples collected (N = 54); 24 couples in the final sample / deposit 46 sub-* folders (23 couples, F 23 / M 23), 91 recordings; README: one couple has onl [...]; task: listening to infant and adult vocalisations and static noise, together vs separate / deposit TaskName sounds; device: NIRSport, 7.81 Hz, 760/850 nm, 8 sources x 7 detectors, 20 channels / deposit 8 sources, 7 detectors, 20 pairs, 7.8125 Hz, 760/850; authors: Azhari A., ..., Esposito G. / deposit Authors: Esposito, Gianluca; Azhari, Atiqah).
- Checked against the files of this deposit (match in code/paper_match/match.json; every fact with deposit value, paper value, verdict, quote and source/page in code/paper_match/MATCH.md).
- Agrees (5): device.sampling_rate_hz (7.81); device.wavelengths_nm (760, 850); placement.n_sources (8); placement.n_detectors (7); placement.n_channels (20).
- Filled in from the paper (4): Manufacturer = NIRx in *_nirs.json (91 files) (doi:10.1038/s41598-020-63596-2, page 7, paragraph 34); ManufacturersModelName = NIRSport in *_nirs.json (91 files) (doi:10.1038/s41598-020-63596-2, page 7, paragraph 34; note: two devices in tandem hyperscanning mode for the together condition); NIRSPlacementScheme = montage similar to the 10-20 system, over superior frontal gyrus, middle frontal gyrus, inferior frontal gyrus (see READ [...] in *_nirs.json (91 files) (doi:10.1038/s41598-020-63596-2, page 7, paragraph 35; note: 'similar to' the 10-20 system; rule: descriptive); EthicsApprovals = All experimental protocols were approved by the ethics committee of the Psychology Programme of Nanyang Technological Un [...] in dataset_description.json (doi:10.1038/s41598-020-63596-2, page 5, paragraph 24).
- Stated by the paper, not in the BIDS metadata of this deposit (documented in MATCH.md, not written into data or participant files) (5): placement.holder (fNIRS cap); placement.regions (superior frontal gyrus, middle frontal gyrus, inferior frontal gyrus, anterior p [...]); participants.age_mean (all: 33.6; mothers: 32.8; fathers: 34.4); participants.age_sd (all: 5.65; mothers: 5.65; fathers: 5.67); participants.population (adults).
- Disagrees (1): participants.n: deposit 46, paper 54. The data were kept; see Known issues.
- Ethics (paper): "All experimental protocols were approved by the ethics committee of the Psychology Programme of Nanyang Technological University, Singapore." (doi:10.1038/s41598-020-63596-2, page 5, paragraph 24); consent: "Informed consent was obtained from all participants prior to the start of the study.".

## Known issues

- Paper/report check, participants.n: the paper states 54 (doi:10.1038/s41598-020-63596-2, page 6, paragraph 27); the deposited data show 46 (match note: 27 couples recorded; 24 couples in the final sample; the release converts 23 couples). The data were kept as released (raw data are the reference).

## Omitted Auxiliary Scripts

References to `code/processing/`, `code/qc/`, and `code/paper_match/` describe upstream/local helper scripts that are omitted from this BIDS release. Dataset version is `1.0.0` (matching `CHANGES` and `dataset_description.json`).
