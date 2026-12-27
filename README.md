# [Predictive Encoders Can Forget Actions as Prediction Error Falls](https://motivicspectra.com/papers/predictive-encoders/)

**[Haoran Yin](https://motivicspectra.com/#ai)** · Working paper · December 26, 2026, revised December 27, 2026

[Paper page and 10-page reading edition](https://motivicspectra.com/papers/predictive-encoders/) · [Author’s homepage](https://motivicspectra.com/) · [Full PDF in this repository](paper.pdf)

Can an encoder make better predictions by forgetting an action it has already learned? In a two-task linear Gaussian model, a predictable nuisance can displace a learned response along a single finite-batch SGD trajectory. Prediction error falls even after accounting for changes in scale. At the same time, a newly fitted observer has more trouble inferring the action from the two encoded frames.

The paper also studies a moving object that sometimes jumps at random. In a pixel experiment, 11 of 64 convolutional encoders lost a previously acquired action response with a sample covariance penalty. The count rose to 24 with a fourfold larger batch. In a further locked study, leaving the products of each sample with itself out of a penalty with an otherwise unchanged formula raised the count from 21 to 41 of 64. These experiments measure action recovery from representations. They leave the effect on planning open.

The full PDF contains the 10-page paper and 163 pages of supporting material. The [reading edition on the author’s website](https://motivicspectra.com/papers/predictive-encoders/main-text.pdf) links directly to the relevant proofs and tables. Both editions include an AI disclosure. Generative AI contributed to the derivations, experiments and writing. The proofs and computational bounds still require independent scrutiny.

## Citation

Please use the [paper page on the author’s website](https://motivicspectra.com/papers/predictive-encoders/) as the reference link. [Download BibTeX](citation.bib).

```bibtex
@unpublished{yin2026predictive,
  author = {Yin, Haoran},
  title  = {Predictive Encoders Can Forget Actions as Prediction Error Falls},
  year   = {2026},
  month  = dec,
  note   = {Working paper, December 26, 2026, revised December 27, 2026},
  url    = {https://motivicspectra.com/papers/predictive-encoders/}
}
```
