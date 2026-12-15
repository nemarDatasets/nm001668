[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001668-blue)](https://doi.org/10.82901/nemar.nm001668)

Derivative EGI EEG subset of the musical-pleasure study: 15 recordings from 14 participants, with acquisition high-pass filtering reported by the paper. Cartool EPH exports are not included.

# Are the new mobile wireless EEG headsets reliable for the evaluation of musical pleasure?

Source: https://doi.org/10.6084/m9.figshare.12936800.v1 (version 1). License: CC-BY-4.0, verified in the version-specific DataCite rights metadata; Figshare API licence fields are empty.

## Scope
The 15 available EGI MFF recordings across S1.zip through S16.zip are converted to BrainVision, totaling 3.881130278 header-measured hours. One participant label represents each upstream S-number. The paper reports 23 recruited people and a 16-person analysis cohort; this conversion contains the 15 MFF recordings from 14 distinct people. People with only EPH exports are excluded. Each recording has 256 scalp channels plus the stored vertex reference channel (257 EEG channels).

The Cartool EPH exports (mobile devices and EGI exports) and marker files are omitted because physical units and channel-column identities are not documented in the inspected files. Exact omitted paths appear below. Archives, native MFF containers, XML, logs and other auxiliary files are omitted after conversion.

## Signals and labels
Task musiclistening denotes the music-listening paradigm; acquisition egi denotes the Electrical Geodesic device. Numbered runs preserve the explicit source file part numbers where one participant has multiple MFF files. Participants listened to eight 90-second excerpts with 30-second pauses and reported pleasure. Source and deposited EGI sampling rates are 1000 Hz. The paper reports a 1 Hz high-pass applied during acquisition. Per-channel low_cutoff uses that documented value; high_cutoff is n/a because the acquisition low-pass cutoff is not specified. This conversion adds no temporal filtering, resampling, ICA or epoch rejection. The subset is conservatively designated derivative for the reported source filtering, and is not the subsequently downsampled and epoched concordance-analysis output.

Voltage scaling comes from the MFF reader. MFF annotations are retained, including acquisition gaps. Labels retain upstream codes without inferred meanings. Source stimulus channels are represented as events rather than extra EEG channels. Subject metadata, acquisition dates and electrode coordinates are omitted.

## Ethics
The study was approved by an independent ethics committee (CPP Ouest V–Rennes; n° 2018-A01653-52)

Verbatim source: https://doi.org/10.1371/journal.pone.0244820

## Omitted Cartool files
- unpacked/S1/S1/S1_EGI.mff/S1_EGI.mff/S1_EGI.mff/signal1.bin.2.mrk
- unpacked/S1/S1/S1_Emotiv/Emotiv/S1_Emotiv.eph
- unpacked/S1/S1/S1_Emotiv/Emotiv/S1_Emotiv.eph.mrk
- unpacked/S1/S1/S1_g.tech/g.tech/AC01GtechS1.eph
- unpacked/S1/S1/S1_g.tech/g.tech/AC01GtechS1.eph.mrk
- unpacked/S2/S2/S2_g.tech/S2_g.tech/g.tech/S2_g.tech.eph
- unpacked/S2/S2/S2_g.tech/S2_g.tech/g.tech/S2_g.tech.eph.mrk
- unpacked/S2/S2/S2_Emotiv/S2_Emotiv/Emotiv/S2_Emotiv.eph
- unpacked/S2/S2/S2_Emotiv/S2_Emotiv/Emotiv/S2_Emotiv.eph.mrk
- unpacked/S3/S3/S3_g.tech/S3_g.tech/S3_g.tech.eph
- unpacked/S3/S3/S3_g.tech/S3_g.tech/S3_g.tech.eph.mrk
- unpacked/S4/S4/S4_g.tech/S4_g.tech/S4_g.tech.eph
- unpacked/S4/S4/S4_g.tech/S4_g.tech/S4_g.tech.eph.mrk
- unpacked/S5/S5/S5_g.tech/S5_g.tech/S5_g.tech.eph
- unpacked/S5/S5/S5_g.tech/S5_g.tech/S5_g.tech.eph.mrk
- unpacked/S5/S5/S5_Emotiv/S5_Emotiv/S5_Emotiv.eph
- unpacked/S5/S5/S5_Emotiv/S5_Emotiv/S5_Emotiv.eph.mrk
- unpacked/S5/S5/S5_EGI/S5_EGI/S5_EGI.eph.mrk
- unpacked/S5/S5/S5_EGI/S5_EGI/S5_EGI.Export.eph
- unpacked/S6/S6/S6_g.tech/S6_g.tech/S6_g.tech.eph
- unpacked/S6/S6/S6_g.tech/S6_g.tech/S6_g.tech.eph.mrk
- unpacked/S6/S6/S6_Emotiv/S6_Emotiv/S6_Emotiv.eph
- unpacked/S6/S6/S6_Emotiv/S6_Emotiv/S6_Emotiv.eph.mrk
- unpacked/S7/S7/S7_g.tech/S7_g.tech/S7_g.tech.eph
- unpacked/S7/S7/S7_g.tech/S7_g.tech/S7_g.tech.eph.mrk
- unpacked/S7/S7/Emotiv/Emotiv/S7_Emotiv.eph
- unpacked/S7/S7/Emotiv/Emotiv/S7_Emotiv.eph.mrk
- unpacked/S8/S8/S8_Emotiv/S8_Emotiv/S8_Emotiv.eph
- unpacked/S8/S8/S8_Emotiv/S8_Emotiv/S8_Emotiv.eph.mrk
- unpacked/S9/S9/S9_Emotiv/S9_Emotiv/S9_Emotiv.eph
- unpacked/S9/S9/S9_Emotiv/S9_Emotiv/S9_Emotiv.eph.mrk
- unpacked/S10/S10/S10_Emotiv/S10_Emotiv/S10_EGI.eph
- unpacked/S10/S10/S10_Emotiv/S10_Emotiv/S10_EGI.eph.mrk
- unpacked/S11/S11/S11_Emotiv/S11_Emotiv/S11_Emotiv.eph
- unpacked/S11/S11/S11_Emotiv/S11_Emotiv/S11_Emotiv.eph.mrk
- unpacked/S12/S12/S12_g.tech/S12_g.tech/S12_g.tech.eph
- unpacked/S12/S12/S12_g.tech/S12_g.tech/S12_g.tech.eph.mrk
- unpacked/S12/S12/S12_EGI/S12_EGI/S12_EGI.eph
- unpacked/S12/S12/S12_EGI/S12_EGI/S12_EGI.eph.mrk
- unpacked/S13/S13/S13_g.tech/S13_g.tech/S13_g.tech.eph
- unpacked/S13/S13/S13_g.tech/S13_g.tech/S13_g.tech.eph.mrk
- unpacked/S13/S13/S13_Emotiv/S13_Emotiv/S13_Emotiv.eph
- unpacked/S13/S13/S13_Emotiv/S13_Emotiv/S13_Emotiv.eph.mrk
- unpacked/S14/S14/S14_g.tech/S14_g.tech/S14_g.tech.eph
- unpacked/S14/S14/S14_g.tech/S14_g.tech/S14_g.tech.eph.mrk
- unpacked/S14/S14/S14_Emotiv/S14_Emotiv/S14_Emotiv.eph
- unpacked/S14/S14/S14_Emotiv/S14_Emotiv/S14_Emotiv.eph.mrk
- unpacked/S15/S15/S15_Emotiv/S15_Emotiv.eph
- unpacked/S15/S15/S15_Emotiv/S15_Emotiv.eph.mrk
- unpacked/S15/S15/S15_g.tech/S15_g.tech.eph
- unpacked/S15/S15/S15_g.tech/S15_g.tech.eph.mrk
- unpacked/S16/S16/S16_g.tech/S16_g.tech/S16_g.tech.eph
- unpacked/S16/S16/S16_g.tech/S16_g.tech/S16_g.tech.eph.mrk
- unpacked/S16/S16/S16_Emotiv/S16_Emotiv/S16_Emotiv.eph
- unpacked/S16/S16/S16_Emotiv/S16_Emotiv/S16_Emotiv.eph.mrk
