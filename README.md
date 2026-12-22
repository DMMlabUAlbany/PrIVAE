# PrIVAE | Geometry-Preserving Supervised Biological Sequence Design

**KDD 2026** · Elham Sadeghi, I-Hsin Lin, Xianqi Deng, Stacy M. Copp, and Petko Bogdanov

[Read the paper on ACM](https://dl.acm.org/doi/abs/10.1145/3770855.3818843) · [Download the code backup on Google Drive](https://drive.google.com/drive/folders/1b4egKmzdscT5vnMuIk53E3rzYnFzET5E)

The Google Drive folder contains a backup of the same code hosted in this repository.

**Research labs** · [DMM Lab at UAlbany](https://www.cs.albany.edu/~petko/lab/) · [Copp Lab at UC Irvine](https://copplab.eng.uci.edu)

## Overview

PrIVAE is a variational autoencoder for designing biological sequences with desired properties. It learns a latent space in which sequences with similar property profiles lie close together. This allows us to generate new candidates by sampling from regions enriched for a target property.

## Workflow

![PrIVAE workflow showing how fluorescence spectra guide graph construction, sequence encoding, and latent space regularization](./workflow.png)

*Overview of our geometry-preserving framework. We model complex biosequence properties ( e.g., fluorescence spectra) as lying on a manifold locally
approximated by a property nearest neighbor graph (PNNG). The PNNG is utilized in two ways in our autoencoder framework: as the structure for GNN layers in
the encoder which smooth sequence representations; and for isometric regularization of the latent space. The resulting property-organized latent space allows for
rational design of new sequences by sampling in target property enriched regions.*

PrIVAE connects sequences with similar measured properties in a nearest-neighbor graph. Graph neural network layers use these connections to smooth sequence representations in the encoder. An isometric regularizer encourages the latent space to preserve the local geometry of the property space.

## Experiments

Each folder contains its own README with dependencies, training instructions, and commands to reproduce the reported results.

| Folder | Design task |
| --- | --- |
| [DNA_AgN](./DNA_AgN/) | Design DNA sequences that stabilize silver nanoclusters with desired fluorescence emission spectra. |
| [peptides](./peptides/) | Design antimicrobial peptides with desired activity profiles across multiple bacterial strains. |

## Citation

If you use PrIVAE in your research, please cite our paper.

```bibtex
@inproceedings{sadeghi2026privae,
  title     = {Geometry-Preserving Supervised Biological Sequence Design},
  author    = {Sadeghi, Elham and Lin, I-Hsin and Deng, Xianqi and Copp, Stacy M. and Bogdanov, Petko},
  booktitle = {Proceedings of the 32nd ACM SIGKDD Conference on Knowledge Discovery and Data Mining V.2},
  series    = {KDD '26},
  year      = {2026},
  pages     = {11948--11959},
  publisher = {Association for Computing Machinery},
  doi       = {10.1145/3770855.3818843}
}
```
