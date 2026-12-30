
# CS-Drift-Dataset

This repository provides the anonymized raw PCAP files of the CS-Drift dataset for encrypted Cobalt Strike traffic detection.

## Dataset Structure

`CS_Drift_Pcap.zip` contains session-level PCAP files that have been pre-partitioned into training, validation, and test sets.

- `Train/`: training set
- `Val/`: validation set
- `Test/`: test sets


Each PCAP file corresponds to an individual network session. The dataset splits are consistent with those used in our experiments.

## Data Anonymization

IP addresses and port numbers have been anonymized, and all TLS payloads remain encrypted.

## Notes

The dataset is provided for academic research on encrypted malicious traffic detection.
