# SPDM as a whole - Tamarin Models

This repository contains all models of the 
'Breaking and Provably Restoring Authentication: A Formal Analysis of SPDM 1.2 including Cross-Protocol Attacks'
paper by [Cas Cremers](https://people.cispa.io/cas.cremers/), [Alexander Dax](https://www.alexanderdax.org/), and [Aurora Naska](https://auroranaska.com/). The full version
of the paper can be found on [eprint](https://eprint.iacr.org/2024/2047).


## Tamarin

To analyze the SPDM composition models, we used the `develop` branch of
Tamarin prover [https://github.com/tamarin-prover/tamarin-prover/tree/develop](https://github.com/tamarin-prover/tamarin-prover/tree/develop).

You can see the concrete git revision we used to produce our results below:

```
tamarin-prover 1.13.0, (C) David Basin, Cas Cremers, Jannik Dreier, Simon Meier, Ralf Sasse, Benedikt Schmidt, 2010-2023
Git revision: caab1ac6e4e6462f4df7227ddedaa6eb8794abc5, branch: develop

This program comes with ABSOLUTELY NO WARRANTY. It is free software, and you
are welcome to redistribute it according to its LICENSE, see
'https://github.com/tamarin-prover/tamarin-prover/blob/master/LICENSE'.
```


Details on how to install the Tamarin prover can be found on [https://tamarin-prover.github.io/](https://tamarin-prover.github.io/manual/master/book/002_installation.html).

## Folder Structure and Files

| Filename                           | Description                                               |
| ---------------------------------- | --------------------------------------------------------- |
| `case_studies.sh`                  | Script to reproduce all results presented in the paper    |
| `tamarin_wrapper.py`               | Python wrapper to run Tamarin with timeouts               |
| `spdm121_mode_switch_attack.spthy` | Initial Mode Switch attack discovered by Tamarin          |
| `spdm121_composition_fix.spthy`    | Fixed SPDM model with the proposed fix shown in the paper |
| `baseline\`                        | Contains precomputed results for comparison (one file per script run) |

## Instructions

### Dependencies

To install all dependencies on Ubuntu for the `tamarin_wrapper.py` file, run

```bash
apt-get install python3
apt-get install python3-pip
pip3 install tabulate matplotlib
```

### Execution

Simply run

```bash
sh case_studies.sh
```

### Results

Compare the results in the `results` folder with the precomputed results in `baseline`,
which hold one file per run of the script with the same name:

| File                                                      | Content                                                        |
| --------------------------------------------------------- | -------------------------------------------------------------- |
| `results/recent_results_spdm121_mode_switch_attack.spthy.csv` | Attack lemmas on the original model                        |
| `results/sanity_results_spdm121_composition_fix.spthy.csv`    | Sanity (reachability) lemmas of the fixed model (`-D=Sanity`) |
| `results/recent_results_spdm121_composition_fix.spthy.csv`    | Secrecy, attestation and authentication lemmas of the fixed model |

Each row has the form `lemma, verified, time in seconds, proof steps, flags`.
The `--prefix` option of `tamarin_wrapper.py` selects the file name prefix
(default `recent`), which keeps runs of the same model with different
preprocessor flags from overwriting each other.

### Troubleshooting

In case you face any timeouts within the results, you can increase the `TIMEOUT` value in the `case_studies.sh` and run it again.

## Contributers

Cas Cremers, Alexander Dax, and Aurora Naska
