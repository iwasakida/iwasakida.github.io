---
layout: page
permalink: /research/
title: "Research"
redirect_from:
  - /publications/
  - /publications.html
---

My astrophysics research applies machine learning and statistical modeling to galaxy spectra, imaging, and cosmological simulations.

## Recent Manuscripts & Drafts (2026)

<ul class="entry-list">
  <li>
    <p class="entry-title">Satellite Quenching Survival</p>
    <p class="entry-desc">Survival analysis and competing-risks estimation of satellite galaxy quenching hazard functions in IllustrisTNG (TNG100-1 and TNG300-1) with observational validation on the DESI DR1 BGS group catalog. Shows a delayed-then-rapid hazard profile dominated by non-merger environmental quenching (98.2%), with non-proportional discrete-hazard models outperforming Cox proportional hazards.</p>
    <div class="entry-links">
      <a class="btn-link" href="https://github.com/iwasakida/SatelliteQuenchingSurvival/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">Paper PDF</a>
      <a class="btn-link" href="https://github.com/iwasakida/SatelliteQuenchingSurvival" target="_blank" rel="noopener noreferrer">GitHub</a>
    </div>
  </li>

  <li>
    <p class="entry-title">Beyond the Hubble Sequence: Shared and Private Multimodal Representations of 273,000 DESI DR1 BGS and Legacy Surveys DR9 Galaxies</p>
    <p class="entry-desc">Factorizes optical spectroscopy and <em>grz</em> imaging into shared (4D), image-private (4D), and spectrum-private (4D) latent coordinates across 273,000 galaxies. Demonstrates high-accuracy image-only transfer to spectroscopic shared coordinates (R² = 0.933) and a continuous galaxy manifold.</p>
    <div class="entry-links">
      <a class="btn-link" href="https://github.com/iwasakida/GalaxyPhysicalTaxonomy/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">Paper PDF</a>
      <a class="btn-link" href="https://github.com/iwasakida/GalaxyPhysicalTaxonomy" target="_blank" rel="noopener noreferrer">GitHub</a>
    </div>
  </li>

  <li>
    <p class="entry-title">Growing Self-Organizing Maps of DESI DR1 Galaxy Spectra</p>
    <p class="entry-desc">Trains a 59-node Growing SOM on 246,822 DESI DR1 BGS rest-frame spectra and projects 307,276 galaxies, improving topographic error (43.84% to 37.02%) and stellar-mass readout MAE (0.369 to 0.338 dex) while mapping physical and spectral gradients.</p>
    <div class="entry-links">
      <a class="btn-link" href="https://github.com/iwasakida/DESI-Growing-SOM/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">Paper PDF</a>
      <a class="btn-link" href="https://github.com/iwasakida/DESI-Growing-SOM" target="_blank" rel="noopener noreferrer">GitHub</a>
    </div>
  </li>

  <li>
    <p class="entry-title">Compact Latent Representations of DESI DR1 Galaxy Spectra</p>
    <p class="entry-desc">Variational autoencoder framework for 307,276 DESI DR1 BGS spectra and SDSS nearby galaxies, studying latent dimensionality, spectral reconstruction, and physical interpretability.</p>
    <div class="entry-links">
      <a class="btn-link" href="https://github.com/iwasakida/GalaxySpectra-VAE" target="_blank" rel="noopener noreferrer">GitHub</a>
    </div>
  </li>
</ul>

## Workshop Paper

<ul class="entry-list">
  <li>
    <p class="entry-title">Extracting an Informative Latent Representation of High-Dimensional Galaxy Spectra</p>
    <p class="entry-meta">Daiki Iwasaki, Suchetha Cooray, Tsutomu T. Takeuchi (2023)</p>
    <p class="entry-desc">Applies variational autoencoders and SHAP interpretability to ~320,000 SDSS nearby galaxy spectra, showing that four latent variables capture key physical properties and spectral features.</p>
    <div class="entry-links">
      <a class="btn-link" href="https://arxiv.org/abs/2311.17414" target="_blank" rel="noopener noreferrer">arXiv</a>
      <a class="btn-link" href="https://github.com/iwasakida/GalaxySpectra-VAE" target="_blank" rel="noopener noreferrer">GitHub</a>
    </div>
  </li>
</ul>

## Thesis & Other Code

<ul class="entry-list">
  <li>
    <p class="entry-title">Master's Thesis (Nagoya University, 2024)</p>
    <p class="entry-desc">LaTeX source and figures studying how learned representations of galaxy spectra and images relate to physical properties.</p>
    <div class="entry-links">
      <a class="btn-link" href="https://github.com/iwasakida/Master-Thesis" target="_blank" rel="noopener noreferrer">GitHub</a>
    </div>
  </li>

  <li>
    <p class="entry-title">Diffusion Models for Galaxy Data</p>
    <p class="entry-desc">Unconditional 1D and 2D U-Net diffusion model implementations for galaxy spectra and galaxy images.</p>
    <div class="entry-links">
      <a class="btn-link" href="https://github.com/iwasakida/GalaxySpectra-Diffusion-Model" target="_blank" rel="noopener noreferrer">Spectra</a>
      <a class="btn-link" href="https://github.com/iwasakida/GalaxyImage-Diffusion-Model" target="_blank" rel="noopener noreferrer">Images</a>
    </div>
  </li>
</ul>
