---
layout: page
permalink: /research/
title: "Research"
title_ja: "研究"
lang_toggle: true
redirect_from:
  - /publications/
  - /publications.html
---

<div data-lang="en">
  <p>My astrophysics research applies machine learning and statistical modeling to galaxy spectra, imaging, and cosmological simulations. Each repository includes a direct manuscript PDF, reproducible code, and bilingual documentation.</p>

  <h2>Recent Manuscripts &amp; Drafts (2026–2027)</h2>

  <ul class="entry-list">
    <li class="research-entry" id="radial-histories">
      <a class="research-thumb" href="https://github.com/iwasakida/GalaxyPhysicalTaxonomy/blob/main/paper/radial-histories/manuscript.pdf" target="_blank" rel="noopener noreferrer">
        <img src="{{ '/images/research/radial_histories.png' | relative_url }}" alt="Radial mass fraction contrasts from MILES and MaStar under three spatial weights" loading="lazy">
      </a>
      <div>
        <p class="entry-title">An outer excess of intermediate-age stars in MaNGA and the limits of agreement between spectral fits</p>
        <ul class="entry-highlights">
          <li>In 1,066 of 1,930 MaNGA galaxies, both stellar models and all three weights give a higher outer mass fraction in stars aged over 0.1 to 1 Gyr (55.2%, 95% interval 52.9–57.4%).</li>
          <li>Of 3,090 simulated pairs with a nonzero contrast, two FIREFLY fits agreed on 1,789 directions. Of these, 60.3% were correct (57.7–62.9%).</li>
          <li>The fits also assigned the same direction to 55.3% of 770 pairs with no true difference. Agreement alone cannot establish where an individual galaxy grew.</li>
        </ul>
        <div class="entry-links">
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyPhysicalTaxonomy/blob/main/paper/radial-histories/manuscript.pdf" target="_blank" rel="noopener noreferrer">Draft PDF</a>
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyPhysicalTaxonomy" target="_blank" rel="noopener noreferrer">GitHub</a>
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyPhysicalTaxonomy/blob/main/paper/radial-histories/README.md" target="_blank" rel="noopener noreferrer">Reproduce</a>
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyPhysicalTaxonomy/blob/main/runs/scale-v1/sfh_controls/scores.csv" target="_blank" rel="noopener noreferrer">Results CSV</a>
        </div>
      </div>
    </li>
    <li class="research-entry" id="galaxy-unmixing">
      <a class="research-thumb" href="https://github.com/iwasakida/GalaxyUnmixing/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">
        <img src="{{ '/images/research/galaxy_unmixing.png' | relative_url }}" alt="Recent major mergers account for 17.25% of image post-merger views and 4.24% of control views." loading="lazy">
      </a>
      <div>
        <p class="entry-title">Image selection weakens the link between intermediate-age stars and recent major mergers in IllustrisTNG</p>
        <ul class="entry-highlights">
          <li>The study compares 565 views of 277 TNG100-1 galaxies and independently refits spectra for 371 MaNGA galaxies.</li>
          <li>Changing only the merger label from history to image selection reduced the difference in the 1–3 Gyr stellar mass fraction from +5.79 to +1.18 percentage points. The paired change was −4.61 points (95% interval −7.46 to −1.89).</li>
          <li>The observed difference was −11.04 points with pPXF. After balancing current activity, morphology and other properties, it narrowed to −1.91 points (−6.95 to +3.15).</li>
        </ul>
        <div class="entry-links">
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyUnmixing/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">Draft PDF</a>
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyUnmixing" target="_blank" rel="noopener noreferrer">GitHub</a>
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyUnmixing/blob/main/README.ja.md" target="_blank" rel="noopener noreferrer">日本語 README</a>
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyUnmixing/blob/main/REPRODUCING.md" target="_blank" rel="noopener noreferrer">Reproduce</a>
        </div>
      </div>
    </li>

    <li class="research-entry">
      <a class="research-thumb" href="https://github.com/iwasakida/SFHBranchDivergence/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">
        <img src="{{ '/images/research/sfh_branch_divergence.png' | relative_url }}" alt="Systematic divergence between archaeological (all-branch) SFH and main progenitor branch SFH across stellar mass and ex-situ fraction" loading="lazy">
      </a>
      <div>
        <p class="entry-title">How Much Does the Archaeological Star Formation History Diverge from a Galaxy's Main Progenitor Branch?</p>
        <ul class="entry-highlights">
          <li><strong>Data:</strong> Full <em>z</em> = 0 TNG100-1 population (12,188/12,200 galaxies, 7,244 FoF groups, log <em>M</em><sub>★</sub> ≥ 9.5; leak-free test 1,760), 422 3D stellar-particle cutouts, plus cross-simulation &amp; multi-<em>z</em> suites (TNG300-1: 996, CAMELS-SIMBA: 1,550, CAMELS-Astrid: 303, TNG100-1 <em>z</em> = 0.5/1.0: 800).</li>
          <li><strong>Method:</strong> Exact BFS all-branch vs. MPB SFH extraction validated against particle ages (<em>r</em> = 0.989, MAE = 0.085 Gyr), five-tier (L0–L4) contamination alert classifiers &amp; CQR 80% prediction intervals, observational noise/2D projection tests, and 2D circular fiber-aperture analysis.</li>
          <li><strong>Key Findings:</strong> |Δ<em>t</em><sub>50</sub>| &gt; 0.5 Gyr hits 19.5% overall, 40.6% at log <em>M</em><sub>★</sub> ≥ 11.0, and 65.9% at ≥ 11.5 (59.7% quenching shift); 34.9% (46.9% massive) of apparent archaeological rejuvenators are merger false positives while 69.6% of true events are missed; L4 achieves <em>W</em><sub>1</sub> &gt; 0.5 Gyr AUROC 0.828 (0.794 under obs. noise; 0.893 zero-shot on TNG300-1); 0.5 <em>R</em><sub>e</sub> fibers worsen MPB divergence due to inside-out core age gradients, with 2.0 <em>R</em><sub>e</sub> IFU as the sweet spot.</li>
        </ul>
        <div class="entry-links">
          <a class="btn-link" href="https://github.com/iwasakida/SFHBranchDivergence/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">Paper PDF</a>
          <a class="btn-link" href="https://github.com/iwasakida/SFHBranchDivergence" target="_blank" rel="noopener noreferrer">GitHub</a>
          <a class="btn-link" href="https://github.com/iwasakida/SFHBranchDivergence/blob/main/README.ja.md" target="_blank" rel="noopener noreferrer">日本語 README</a>
        </div>
      </div>
    </li>

    <li class="research-entry">
      <a class="research-thumb" href="https://github.com/iwasakida/GalaxyFlow256" target="_blank" rel="noopener noreferrer">
        <img src="{{ '/images/research/galaxy_flow_256.png' | relative_url }}" alt="256x256 Conditional Latent Flow Matching galaxy generation grid across stellar mass and SFR" loading="lazy">
      </a>
      <div>
        <p class="entry-title">GalaxyFlow256: Multi-Band 256×256 Conditional Latent Flow Matching for Realistic Galaxy Synthesis (Optical &amp; JWST)</p>
        <ul class="entry-highlights">
          <li><strong>Data:</strong> 4,509 crisp nearby Optical galaxies (SDSS DR17 + MaNGA DR17, 19,212 views) + 1,735 ultra-clean (SNR ≥ 30) 4-field JWST NIRCam galaxies across CEERS, GOODS-S, PRIMER-COSMOS, and PRIMER-UDS (<em>z</em> = 0.12–3.2, 23,752 SW/LW views).</li>
          <li><strong>Method:</strong> <strong>Zero-VAE 256×256 Pixel-Space Flow Matching</strong> (lossless 4×4 <code>PixelUnshuffle</code> 22.3M U-Net, Simple Diffusion <code>shift=3.0</code>, Sobel edge loss) conditioned on 5D (<em>M</em><sub>★</sub>, SFR, sSFR, <em>b/a</em>, concentration <em>C</em> = <em>R</em><sub>90</sub>/<em>R</em><sub>50</sub>), plus 23.1M latent Optical &amp; experimental JWST multi-band variants.</li>
          <li><strong>Key Findings:</strong> Synthesizes crisp grand-design spirals, barred disks, and ellipticals; enables cross-band Optical ↔ JWST-SW ↔ JWST-LW translation from a shared latent seed; powers the cosmic merger-tree visualization in <code>MergerTreeInfoLimit</code>.</li>
        </ul>
        <div class="entry-links">
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyFlow256" target="_blank" rel="noopener noreferrer">GitHub</a>
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyFlow256/blob/main/README.ja.md" target="_blank" rel="noopener noreferrer">日本語 README</a>
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyFlow256/blob/main/figures/fig_multiband_comparison_256.png" target="_blank" rel="noopener noreferrer">Optical vs JWST</a>
        </div>
      </div>
    </li>

    <li class="research-entry">
      <a class="research-thumb" href="https://github.com/iwasakida/MergerTreeInfoLimit/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">
        <img src="{{ '/images/research/merger_tree_cosmic.png' | relative_url }}" alt="Cosmic merger tree visualized with Conditional Tree-GNN and 256x256 Latent Flow Matching" loading="lazy">
      </a>
      <div>
        <p class="entry-title">Mapping the Information Limits of Galaxy Observables in Reconstructing Baryonic Merger Trees with Conditional Tree-GNNs</p>
        <ul class="entry-highlights">
          <li><strong>Data:</strong> 9,858 IllustrisTNG TNG100-1 galaxies (<em>z</em> ∈ {0, 0.5, 1}) with 7 Gyr pruned baryonic merger trees (triple leak-free split; 1,438 test) + 480 TNG300-1 galaxies (zero-shot).</li>
          <li><strong>Method:</strong> Autoregressive Conditional Tree-GNN (FiLM + MDN) generating calibrated posterior tree ensembles across five nested observable tiers (L0–L4), paired with <code>GalaxyFlow256</code> for node-level 256×256 galaxy visualization.</li>
          <li><strong>Key Findings:</strong> Stellar population/structure (L2) boosts mass-assembly skill 2.3× (0.489); environment (L3) breaks long-timescale gas-stripping degeneracy; kinematics (L4) achieves top Major-merger AUROC (0.883 at 0–1 Gyr) with 79–84% 80% CI coverage.</li>
        </ul>
        <div class="entry-links">
          <a class="btn-link" href="https://github.com/iwasakida/MergerTreeInfoLimit/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">Paper PDF</a>
          <a class="btn-link" href="https://github.com/iwasakida/MergerTreeInfoLimit" target="_blank" rel="noopener noreferrer">GitHub</a>
          <a class="btn-link" href="https://github.com/iwasakida/MergerTreeInfoLimit/blob/main/README.ja.md" target="_blank" rel="noopener noreferrer">日本語 README</a>
        </div>
      </div>
    </li>

    <li class="research-entry">
      <a class="research-thumb" href="https://github.com/iwasakida/SatelliteQuenchingSurvival/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">
        <img src="{{ '/images/research/satellite_quenching_survival.png' | relative_url }}" alt="Satellite star-forming survival curves and smoothed quenching hazard functions" loading="lazy">
      </a>
      <div>
        <p class="entry-title">Estimating the Quenching Hazard Function of Satellite Galaxies via Survival Analysis and Competing Risks</p>
        <ul class="entry-highlights">
          <li><strong>Data:</strong> 7,826 TNG100-1 satellites (6,853 at-risk; FoF-stratified split), 32,163 DESI DR1 BGS observed satellites, 1,550 TNG300-1 zero-shot satellites, and 1,974 <em>z</em> = 0.5 → 0 forward-tracked satellites.</li>
          <li><strong>Method:</strong> Kernel-smoothed hazard, Aalen–Johansen competing risks (environment vs. mergers), and non-proportional <code>Discrete-Hazard-HGB</code> across 3D infall to projected phase space (PPS).</li>
          <li><strong>Key Findings:</strong> Robust delayed-then-rapid hazard (3.66× rise; 98.2% non-merger environmental); C-index 0.836 (vs. Cox-PH 0.811); 3D-to-PPS projection loses only −0.002 C-index; strong DESI agreement within <em>R</em><sub>200</sub> (<em>r</em> = 0.942).</li>
        </ul>
        <div class="entry-links">
          <a class="btn-link" href="https://github.com/iwasakida/SatelliteQuenchingSurvival/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">Paper PDF</a>
          <a class="btn-link" href="https://github.com/iwasakida/SatelliteQuenchingSurvival" target="_blank" rel="noopener noreferrer">GitHub</a>
          <a class="btn-link" href="https://github.com/iwasakida/SatelliteQuenchingSurvival/blob/main/README.ja.md" target="_blank" rel="noopener noreferrer">日本語 README</a>
        </div>
      </div>
    </li>

    <li class="research-entry">
      <a class="research-thumb" href="https://github.com/iwasakida/GalaxyPhysicalTaxonomy/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">
        <img src="{{ '/images/research/galaxy_physical_taxonomy.png' | relative_url }}" alt="Bidirectional real-galaxy atlas pairing Legacy Surveys DR9 cutouts with DESI spectra" loading="lazy">
      </a>
      <div>
        <p class="entry-title">Beyond the Hubble Sequence: Shared and Private Multimodal Representations of 273,000 DESI DR1 BGS and Legacy Surveys DR9 Galaxies</p>
        <ul class="entry-highlights">
          <li>We paired 273,200 DESI DR1 spectra with Legacy Surveys DR9 images and learned 12 shared and modality-specific coordinates.</li>
          <li>On 921 held-out queries, top-ten retrieval reached 47.2% and 47.0% in opposite directions. Direct concatenation gave lower stellar-mass error on the 172 test galaxies with mass labels.</li>
          <li>Of the original 149 MaNGA galaxies, 131 contributed to spectral pretraining. The expanded validation uses 2,126 new galaxies with no representation-training overlap.</li>
        </ul>
        <div class="entry-links">
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyPhysicalTaxonomy/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">Paper PDF</a>
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyPhysicalTaxonomy" target="_blank" rel="noopener noreferrer">GitHub</a>
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyPhysicalTaxonomy/blob/main/README.ja.md" target="_blank" rel="noopener noreferrer">日本語 README</a>
        </div>
      </div>
    </li>

    <li class="research-entry">
      <a class="research-thumb" href="https://github.com/iwasakida/DESI-Growing-SOM/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">
        <img src="{{ '/images/research/desi_growing_som.png' | relative_url }}" alt="Growing SOM node-level stellar mass, SFR, and sSFR maps for 307,276 DESI galaxies" loading="lazy">
      </a>
      <div>
        <p class="entry-title">Growing Self-Organizing Maps of DESI DR1 Galaxy Spectra: Training-Set Size and the Physical Structure of the Map</p>
        <ul class="entry-highlights">
          <li><strong>Data:</strong> 307,276 DESI DR1 BGS rest-frame spectra (4,096 bins; sky-disjoint split: 246,822 train / 29,830 val / 30,624 test) matched to FastSpecFit v4.0.</li>
          <li><strong>Method:</strong> Mask-aware Growing SOM comparing 1,200-galaxy pilots against a full 246,822-galaxy mini-batch fit (59 nodes) with validation-calibrated test readout.</li>
          <li><strong>Key Findings:</strong> Reduces test topographic error from 43.84% to 37.02% and stellar-mass MAE from 0.369 to 0.338 dex while mapping continuous stellar-population and emission-line gradients.</li>
        </ul>
        <div class="entry-links">
          <a class="btn-link" href="https://github.com/iwasakida/DESI-Growing-SOM/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">Paper PDF</a>
          <a class="btn-link" href="https://github.com/iwasakida/DESI-Growing-SOM" target="_blank" rel="noopener noreferrer">GitHub</a>
          <a class="btn-link" href="https://github.com/iwasakida/DESI-Growing-SOM/blob/main/README.ja.md" target="_blank" rel="noopener noreferrer">日本語 README</a>
        </div>
      </div>
    </li>

    <li class="research-entry">
      <a class="research-thumb" href="https://github.com/iwasakida/GalaxySpectra-VAE/blob/research/desi-vae-figures/manuscript/desi-galaxy-manifold/manuscript.pdf" target="_blank" rel="noopener noreferrer">
        <img src="{{ '/images/research/galaxy_spectra_vae.png' | relative_url }}" alt="Median D_n(4000), H-alpha+[N II] EW, and [O III] 5007 EW maps on PC1-PC2 of the 6D DESI VAE" loading="lazy">
      </a>
      <div>
        <p class="entry-title">A Six-Dimensional Representation of Nearby Galaxy Spectra with DESI DR1</p>
        <ul class="entry-highlights">
          <li><strong>Data:</strong> 307,276 DESI DR1 BGS rest-frame spectra (balanced Bright/Faint; 246,822 train / 29,830 val / 30,624 test across disjoint HEALPix blocks).</li>
          <li><strong>Method:</strong> Noise- and mask-aware 1D convolutional VAE (<em>d</em> = 3, 4, 6, 8, 16), importance-sampled log predictive density (LPD) selection, grouped wavelength-band SHAP, and noise-injection tests.</li>
          <li><strong>Key Findings:</strong> Six coordinates meet the 0.005 nat/bin LPD tolerance (test deficit 0.00024 nat/bin vs. 16D), with reproducible physical axes (cross-seed ρ = 0.55–0.96) and localized [O III]/[O II] SHAP responses.</li>
        </ul>
        <div class="entry-links">
          <a class="btn-link" href="https://github.com/iwasakida/GalaxySpectra-VAE/blob/research/desi-vae-figures/manuscript/desi-galaxy-manifold/manuscript.pdf" target="_blank" rel="noopener noreferrer">Paper PDF</a>
          <a class="btn-link" href="https://github.com/iwasakida/GalaxySpectra-VAE/tree/research/desi-vae-figures" target="_blank" rel="noopener noreferrer">GitHub</a>
          <a class="btn-link" href="https://github.com/iwasakida/GalaxySpectra-VAE/blob/research/desi-vae-figures/README.ja.md" target="_blank" rel="noopener noreferrer">日本語 README</a>
        </div>
      </div>
    </li>
  </ul>

  <h2>Workshop Paper</h2>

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

  <h2>Thesis &amp; Other Code</h2>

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
</div>

<div data-lang="ja" hidden>
  <p>銀河の分光・撮像観測データおよび宇宙論的シミュレーションに機械学習・統計モデリングを適用した研究をまとめています。各リポジトリから論文 PDF・再現コード・日英 README に直接アクセスできます。</p>

  <h2>近年の論文・草稿 (2026–2027)</h2>

  <ul class="entry-list">
    <li class="research-entry" id="radial-histories-ja">
      <a class="research-thumb" href="https://github.com/iwasakida/GalaxyPhysicalTaxonomy/blob/main/paper/radial-histories/manuscript.pdf" target="_blank" rel="noopener noreferrer">
        <img src="{{ '/images/research/radial_histories.png' | relative_url }}" alt="銀河の内外差を二つのモデルと三つの重みで比較" loading="lazy">
      </a>
      <div>
        <p class="entry-title">MaNGA銀河の外側で大きい中間年齢星の質量寄与と、分光モデルの一致から分かること</p>
        <ul class="entry-highlights">
          <li>観測した1,930銀河のうち、1,066件（55.2%、95%区間52.9〜57.4%）で、2モデルと3種類の重みの全条件で1億年超〜10億年の星の質量寄与が外側で大きくなりました。</li>
          <li>真の内外差がある模擬3,090組で、2モデルが一致した1,789組の正答率は60.3%（57.7〜62.9%）でした。</li>
          <li>真の差がゼロの770組でも55.3%が同じ方向を示しました。個々の銀河の成長方向を確定するには、別の制約が必要です。</li>
        </ul>
        <div class="entry-links">
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyPhysicalTaxonomy/blob/main/paper/radial-histories/manuscript.pdf" target="_blank" rel="noopener noreferrer">草稿PDF</a>
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyPhysicalTaxonomy" target="_blank" rel="noopener noreferrer">GitHub</a>
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyPhysicalTaxonomy/blob/main/paper/radial-histories/README.ja.md" target="_blank" rel="noopener noreferrer">再現手順</a>
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyPhysicalTaxonomy/blob/main/runs/scale-v1/sfh_controls/REPORT.md" target="_blank" rel="noopener noreferrer">日本語の結果</a>
        </div>
      </div>
    </li>
    <li class="research-entry" id="galaxy-unmixing-ja">
      <a class="research-thumb" href="https://github.com/iwasakida/GalaxyUnmixing/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">
        <img src="{{ '/images/research/galaxy_unmixing.png' | relative_url }}" alt="過去2 Gyrの大合体を経験した割合は、画像で選んだ合体後群で17.25%、対照群で4.24%。" loading="lazy">
      </a>
      <div>
        <p class="entry-title">画像から合体銀河を選ぶと、中間年齢の星と最近の大合体との関係が弱まる</p>
        <ul class="entry-highlights">
          <li>TNG100-1の277銀河・565投影で合体の判定基準を比較し、別途MaNGAの実銀河371件のスペクトルを再解析しました。</li>
          <li>同じ投影で合体履歴から画像判定に切り替えると、1〜3 Gyrの星質量割合の群間差は+5.79から+1.18ポイントに縮小しました。変化は−4.61ポイント（95%区間 −7.46〜−1.89）です。</li>
          <li>実銀河のpPXFによる群間差は−11.04ポイントでした。現在の星形成活動や形態などを揃えると−1.91ポイント（−6.95〜+3.15）となり、符号は確定できませんでした。</li>
        </ul>
        <div class="entry-links">
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyUnmixing/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">論文草稿 PDF</a>
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyUnmixing" target="_blank" rel="noopener noreferrer">GitHub</a>
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyUnmixing/blob/main/README.ja.md" target="_blank" rel="noopener noreferrer">日本語 README</a>
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyUnmixing/blob/main/REPRODUCING.md" target="_blank" rel="noopener noreferrer">再現手順</a>
        </div>
      </div>
    </li>

    <li class="research-entry">
      <a class="research-thumb" href="https://github.com/iwasakida/SFHBranchDivergence/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">
        <img src="{{ '/images/research/sfh_branch_divergence.png' | relative_url }}" alt="恒星質量帯別・ex-situ 率別の考古学的 SFH と主枝 SFH の乖離および若返り汚染" loading="lazy">
      </a>
      <div>
        <p class="entry-title">観測的な「恒星年齢分布の SFH」と銀河本体の「主枝 SFH」はどれだけズレるか</p>
        <ul class="entry-highlights">
          <li><strong>使用データ：</strong>TNG100-1 <em>z</em> = 0 全母集団 12,188/12,200 銀河（7,244 FoF 群・凍結テスト 1,760）、3次元恒星粒子 422 銀河、TNG300-1（996）・CAMELS-SIMBA（1,550）・CAMELS-Astrid（303）・TNG100-1 <em>z</em> = 0.5/1.0（800）。</li>
          <li><strong>手法：</strong>厳密 BFS による全合流枝合算 SFH と主枝 SFH を恒星粒子で妥当性検証（<em>r</em> = 0.989、MAE = 0.085 Gyr）し、観測量 5 階層（L0–L4）から乖離リスク警告・CQR 80% 予測区間を学習。観測誤差・2D 投影・ファイバー開口・異物理モデル・赤方偏移依存性を検証。</li>
          <li><strong>主な成果：</strong>|Δ<em>t</em><sub>50</sub>| &gt; 0.5 Gyr が全体 19.5%・log <em>M</em><sub>★</sub> ≥ 11.0 で 40.6%・≥ 11.5 で 65.9%（クエンチング時刻ズレ 59.7%）。見かけの若返りの 34.9%（大質量 46.9%）が合体由来の偽陽性で、真の若返りの 69.6% が見逃される。L4 は <em>W</em><sub>1</sub> &gt; 0.5 Gyr で AUROC 0.828（観測ノイズ下 0.794、TNG300-1 ゼロショット 0.893）を達成し、0.5 <em>R</em><sub>e</sub> 中心開口は中心高齢化バイアスで逆に悪化（2.0 <em>R</em><sub>e</sub> が最適）することを実証。</li>
        </ul>
        <div class="entry-links">
          <a class="btn-link" href="https://github.com/iwasakida/SFHBranchDivergence/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">論文 PDF</a>
          <a class="btn-link" href="https://github.com/iwasakida/SFHBranchDivergence/blob/main/README.ja.md" target="_blank" rel="noopener noreferrer">日本語 README</a>
          <a class="btn-link" href="https://github.com/iwasakida/SFHBranchDivergence" target="_blank" rel="noopener noreferrer">GitHub</a>
        </div>
      </div>
    </li>

    <li class="research-entry">
      <a class="research-thumb" href="https://github.com/iwasakida/GalaxyFlow256" target="_blank" rel="noopener noreferrer">
        <img src="{{ '/images/research/galaxy_flow_256.png' | relative_url }}" alt="星質量と星形成率を条件とした 256x256 条件付き生成銀河グリッド" loading="lazy">
      </a>
      <div>
        <p class="entry-title">GalaxyFlow256：物理量・赤方偏移・バンド条件付き 256×256 近傍＆JWST 銀河生成モデル</p>
        <ul class="entry-highlights">
          <li><strong>使用データ：</strong>近傍可視光 4,509 銀河（SDSS DR17 + MaNGA DR17、19,212 ビュー）＋ 4大ディープフィールド（CEERS・GOODS-S・PRIMER-COSMOS・PRIMER-UDS）の SNR ≥ 30 超クリーン JWST NIRCam 1,735 銀河（<em>z</em> = 0.12–3.2、SW/LW 計 23,752 ビュー）。</li>
          <li><strong>手法：</strong><strong>VAE 不使用の 256×256 ピクセル空間 Flow Matching</strong>（完全可逆 4×4 <code>PixelUnshuffle</code> 22.3M U-Net、Simple Diffusion <code>shift=3.0</code>、Sobel 鮮鋭化損失、5次元条件 <em>M</em><sub>★</sub>, SFR, sSFR, <em>b/a</em>, 集中度 <em>C</em> = <em>R</em><sub>90</sub>/<em>R</em><sub>50</sub>）に加え、23.1M 潜在空間 Optical 専用・JWST マルチバンド実験版を構築。</li>
          <li><strong>主な成果：</strong>グランドデザイン渦巻・棒渦巻・楕円銀河を高精細に生成し、同一シードから Optical ↔ JWST-SW ↔ JWST-LW のバンド切替を実現。<code>MergerTreeInfoLimit</code> のコズミック・マージャーツリー可視化にも統合。</li>
        </ul>
        <div class="entry-links">
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyFlow256/blob/main/README.ja.md" target="_blank" rel="noopener noreferrer">日本語 README</a>
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyFlow256" target="_blank" rel="noopener noreferrer">GitHub</a>
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyFlow256/blob/main/figures/fig_multiband_comparison_256.png" target="_blank" rel="noopener noreferrer">Optical vs JWST 比較</a>
        </div>
      </div>
    </li>

    <li class="research-entry">
      <a class="research-thumb" href="https://github.com/iwasakida/MergerTreeInfoLimit/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">
        <img src="{{ '/images/research/merger_tree_cosmic.png' | relative_url }}" alt="Conditional Tree-GNN と 256x256 Latent Flow Matching によるコズミック・マージャーツリー可視化" loading="lazy">
      </a>
      <div>
        <p class="entry-title">条件付き Tree-GNN によるバリオン付き銀河合体ツリーの生成と「観測量の情報限界」の可視化</p>
        <ul class="entry-highlights">
          <li><strong>使用データ：</strong>IllustrisTNG TNG100-1 の 9,858 銀河（z = 0, 0.5, 1）と過去 7 Gyr バリオン合体ツリー（3重リーク防止分割・テスト 1,438）＋ TNG300-1 480 銀河（ゼロショット検証）。</li>
          <li><strong>手法：</strong>自己回帰型 Conditional Tree-GNN（FiLM + MDN）により観測量 5 階層（L0〜L4）ごとの合体ツリー事後分布を生成・比較し、<code>GalaxyFlow256</code> で各ノードを 256×256 銀河画像として可視化。</li>
          <li><strong>主な成果：</strong>星種族・構造（L2）で質量成長史スキルが 2.3 倍（0.489）、環境（L3）で長期ガス剥離縮退を解消、運動学（L4）で Major 合体 AUROC 0.883（0–1 Gyr）と 80% 信用区間カバレッジ 79–84% を達成。</li>
        </ul>
        <div class="entry-links">
          <a class="btn-link" href="https://github.com/iwasakida/MergerTreeInfoLimit/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">論文 PDF</a>
          <a class="btn-link" href="https://github.com/iwasakida/MergerTreeInfoLimit/blob/main/README.ja.md" target="_blank" rel="noopener noreferrer">日本語 README</a>
          <a class="btn-link" href="https://github.com/iwasakida/MergerTreeInfoLimit" target="_blank" rel="noopener noreferrer">GitHub</a>
        </div>
      </div>
    </li>

    <li class="research-entry">
      <a class="research-thumb" href="https://github.com/iwasakida/SatelliteQuenchingSurvival/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">
        <img src="{{ '/images/research/satellite_quenching_survival.png' | relative_url }}" alt="親ハロー質量別・恒星質量別の衛星銀河星形成生存曲線とクエンチング・ハザード関数" loading="lazy">
      </a>
      <div>
        <p class="entry-title">生存時間解析と競合リスクによる衛星銀河クエンチング・ハザード関数の推定と投影位相空間の復元限界</p>
        <ul class="entry-highlights">
          <li><strong>使用データ：</strong>TNG100-1 衛星 7,826 銀河（落下時星形成 6,853、FoF 群層化分割）、DESI DR1 BGS 実観測衛星 32,163 天体、TNG300-1 外部 1,550 衛星、z=0.5→0 前方追跡 1,974 衛星。</li>
          <li><strong>手法：</strong>カーネル平滑化ハザード、Aalen–Johansen 競合リスク（環境 vs 合体）、非比例 <code>Discrete-Hazard-HGB</code> を 3D 落下物理から投影位相空間（PPS）まで評価。</li>
          <li><strong>主な成果：</strong>遅延→急上昇型ハザード（3.66 倍上昇・非合体環境主導 98.2%）、C-index 0.836（Cox-PH 0.811）、3D→PPS 射影損失は −0.002 と極小、ビリアル半径内で DESI と強く一致（r = 0.942）。</li>
        </ul>
        <div class="entry-links">
          <a class="btn-link" href="https://github.com/iwasakida/SatelliteQuenchingSurvival/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">論文 PDF</a>
          <a class="btn-link" href="https://github.com/iwasakida/SatelliteQuenchingSurvival/blob/main/README.ja.md" target="_blank" rel="noopener noreferrer">日本語 README</a>
          <a class="btn-link" href="https://github.com/iwasakida/SatelliteQuenchingSurvival" target="_blank" rel="noopener noreferrer">GitHub</a>
        </div>
      </div>
    </li>

    <li class="research-entry">
      <a class="research-thumb" href="https://github.com/iwasakida/GalaxyPhysicalTaxonomy/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">
        <img src="{{ '/images/research/galaxy_physical_taxonomy.png' | relative_url }}" alt="Legacy Surveys DR9 画像と DESI DR1 スペクトルの双方向実銀河アトラス" loading="lazy">
      </a>
      <div>
        <p class="entry-title">ハッブル系列を超えて：27.3 万天体の DESI DR1 BGS 分光と Legacy Surveys DR9 画像の共有・固有マルチモーダル表現</p>
        <ul class="entry-highlights">
          <li>DESI DR1とLegacy Surveys DR9の273,200銀河から、画像と分光に共通する情報とそれぞれに固有の情報を12座標で表現しました。</li>
          <li>凍結テストの検索対象921件で、双方向の上位10件に正解が入る割合は47.2%と47.0%でした。恒星質量のテスト172件では単純連結の誤差が最小でした。</li>
          <li>当初のMaNGA標本149件中131件は分光モデルの事前学習と重複しました。追加検証では重複のない2,126件を使いました。</li>
        </ul>
        <div class="entry-links">
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyPhysicalTaxonomy/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">論文 PDF</a>
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyPhysicalTaxonomy/blob/main/README.ja.md" target="_blank" rel="noopener noreferrer">日本語 README</a>
          <a class="btn-link" href="https://github.com/iwasakida/GalaxyPhysicalTaxonomy" target="_blank" rel="noopener noreferrer">GitHub</a>
        </div>
      </div>
    </li>

    <li class="research-entry">
      <a class="research-thumb" href="https://github.com/iwasakida/DESI-Growing-SOM/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">
        <img src="{{ '/images/research/desi_growing_som.png' | relative_url }}" alt="DESI DR1 30.7万銀河の Growing SOM ノード別恒星質量・SFR・sSFR マップ" loading="lazy">
      </a>
      <div>
        <p class="entry-title">DESI DR1 銀河スペクトルの Growing Self-Organizing Map：学習データ規模とマップの物理構造</p>
        <ul class="entry-highlights">
          <li><strong>使用データ：</strong>DESI DR1 BGS 静止系スペクトル 307,276 銀河（4,096 ビン、空域分割：学習 246,822 / 検証 29,830 / テスト 30,624）＋ FastSpecFit v4.0。</li>
          <li><strong>手法：</strong>マスク対応 Growing SOM により 1,200 銀河試行版と全 246,822 銀河ミニバッチ学習（59 ノード）を同一テスト分割で比較。</li>
          <li><strong>主な成果：</strong>テストのトポロジー誤差を 43.84% → 37.02%、恒星質量読み出し MAE を 0.369 → 0.338 dex へ改善し、星種族・輝線の連続勾配を可視化。</li>
        </ul>
        <div class="entry-links">
          <a class="btn-link" href="https://github.com/iwasakida/DESI-Growing-SOM/blob/main/paper/manuscript.pdf" target="_blank" rel="noopener noreferrer">論文 PDF</a>
          <a class="btn-link" href="https://github.com/iwasakida/DESI-Growing-SOM/blob/main/README.ja.md" target="_blank" rel="noopener noreferrer">日本語 README</a>
          <a class="btn-link" href="https://github.com/iwasakida/DESI-Growing-SOM" target="_blank" rel="noopener noreferrer">GitHub</a>
        </div>
      </div>
    </li>

    <li class="research-entry">
      <a class="research-thumb" href="https://github.com/iwasakida/GalaxySpectra-VAE/blob/research/desi-vae-figures/manuscript/desi-galaxy-manifold/manuscript.pdf" target="_blank" rel="noopener noreferrer">
        <img src="{{ '/images/research/galaxy_spectra_vae.png' | relative_url }}" alt="6次元 DESI 分光 VAE の PC1-PC2 平面における D_n(4000)・Hα・[O III] 中央値マップ" loading="lazy">
      </a>
      <div>
        <p class="entry-title">DESI DR1 近傍銀河スペクトルの 6 次元潜在表現と物理的解釈</p>
        <ul class="entry-highlights">
          <li><strong>使用データ：</strong>DESI DR1 BGS 静止系スペクトル 307,276 銀河（Bright/Faint 同数、空域非重複 HEALPix 分割）。</li>
          <li><strong>手法：</strong>誤差・マスク対応 1D 畳み込み VAE（d = 3, 4, 6, 8, 16）、重要度サンプリングによる予測対数尤度（LPD）評価、波長帯別 SHAP、ノイズ注入試験。</li>
          <li><strong>主な成果：</strong>6 次元で 0.005 nat/bin の LPD 許容幅を達成（16 次元比のテスト差 0.00024 nat/bin）、再現性のある物理軸（シード間 ρ = 0.55–0.96）と [O III]/[O II] 帯 SHAP 応答を確認。</li>
        </ul>
        <div class="entry-links">
          <a class="btn-link" href="https://github.com/iwasakida/GalaxySpectra-VAE/blob/research/desi-vae-figures/manuscript/desi-galaxy-manifold/manuscript.pdf" target="_blank" rel="noopener noreferrer">論文 PDF</a>
          <a class="btn-link" href="https://github.com/iwasakida/GalaxySpectra-VAE/blob/research/desi-vae-figures/README.ja.md" target="_blank" rel="noopener noreferrer">日本語 README</a>
          <a class="btn-link" href="https://github.com/iwasakida/GalaxySpectra-VAE/tree/research/desi-vae-figures" target="_blank" rel="noopener noreferrer">GitHub</a>
        </div>
      </div>
    </li>
  </ul>

  <h2>ワークショップ論文</h2>

  <ul class="entry-list">
    <li>
      <p class="entry-title">Extracting an Informative Latent Representation of High-Dimensional Galaxy Spectra</p>
      <p class="entry-meta">Daiki Iwasaki, Suchetha Cooray, Tsutomu T. Takeuchi (2023)</p>
      <p class="entry-desc">SDSS 近傍銀河スペクトル約 32 万本に VAE と SHAP を適用し、4 次元潜在表現が主要物理量と波長特徴を捉えることを示したワークショップ論文。</p>
      <div class="entry-links">
        <a class="btn-link" href="https://arxiv.org/abs/2311.17414" target="_blank" rel="noopener noreferrer">arXiv</a>
        <a class="btn-link" href="https://github.com/iwasakida/GalaxySpectra-VAE" target="_blank" rel="noopener noreferrer">GitHub</a>
      </div>
    </li>
  </ul>

  <h2>修士論文・その他のコード</h2>

  <ul class="entry-list">
    <li>
      <p class="entry-title">修士論文（名古屋大学、2024）</p>
      <p class="entry-desc">銀河スペクトルおよび銀河画像の潜在表現と物理量の関係をまとめた修士論文の LaTeX ソースと図版。</p>
      <div class="entry-links">
        <a class="btn-link" href="https://github.com/iwasakida/Master-Thesis" target="_blank" rel="noopener noreferrer">GitHub</a>
      </div>
    </li>

    <li>
      <p class="entry-title">銀河データ向け拡散モデル</p>
      <p class="entry-desc">銀河スペクトル（1D U-Net）および銀河画像（2D U-Net）の無条件拡散モデル実装。</p>
      <div class="entry-links">
        <a class="btn-link" href="https://github.com/iwasakida/GalaxySpectra-Diffusion-Model" target="_blank" rel="noopener noreferrer">スペクトル</a>
        <a class="btn-link" href="https://github.com/iwasakida/GalaxyImage-Diffusion-Model" target="_blank" rel="noopener noreferrer">画像</a>
      </div>
    </li>
  </ul>
</div>
