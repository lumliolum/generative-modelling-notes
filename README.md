# LaTeX Notes

This repository contains LaTeX notes and write-ups on diffusion models, score matching, and related topics. I prepared these notes while reading various papers.

## Contents

- Subfolders:
  - Diffusion Models: Contains notes on DDPM and DDIM. DDIM is something I don't understand fully, so it's incomplete as of now.
  - Discrete Diffusion: Contains notes on [simple and generalized masked diffusion](https://arxiv.org/abs/2406.04329) by Jiaxin Shi, Arnaud Doucet et al.
  - Discrete Score Matching
    - [Concrete Score Matching](https://arxiv.org/abs/2211.00802) by Chenling Meng et al.
    - CTMC view of discrete diffusion discusses ideas from [A Continuous Time Framework for Discrete Denoising Models](https://arxiv.org/abs/2205.14987) by Andrew Campbell et al. and [Score based Discrete Diffusion Models](https://arxiv.org/abs/2211.16750) by Haorun Sun et al.
    - Sampling binary data notes are incomplete, but the ideas are from this ICML [paper](https://arxiv.org/abs/2502.00557) by Francis Bach et al.
  - Score matching contains notes on the original score matching paper by Aapo Hyvärinen, as well as some notes on denoising score matching.
  - Inverse and diffusion contains ideas on training diffusion models with noisy data. One interesting paper I found was [GSURE based diffusion](https://arxiv.org/abs/2305.13128), where GSURE stands for Generalized Stein's Unbiased Risk Estimate. I was also exploring how to solve linear inverse problems using diffusion. One notable paper is [DDRM](https://arxiv.org/abs/2201.11793), which I found interesting but haven't made notes on yet.
  - Talks contains documents from presentations I gave in lab reading groups. One was on concrete score matching, and the other was an introduction to stochastic integration and SDEs.

There is another interesting sampling method introduced by Saremi and Francis Bach called multi-measurement view (which I found particularly elegant when I first heard about it). It is an extension to walk jump sampling.

Note: Some notes are incomplete, and I suggest cross-referencing them with the original papers. There are sections I don't cover at all, so these notes are not self-contained.

## Future Plans

As for future plans, I plan to explore conditional diffusion further. Some of the important topics I want to cover are classifier guidance, classifier-free guidance, etc. I have some idea of how they work, but it's only at a surface level.

## Contact

These are personal notes, so I cannot guarantee their correctness, there may be errors. Please let me know if you find any mistakes. You are free to use these notes, but please include a link back to this repository as a reference.
