---
layout: page
permalink: /projects/
title: "Projects"
redirect_from:
  - /portfolio/
---

Personal web applications built for everyday use with friends and family.

<ul class="entry-list">
  <li id="riglab" class="project-entry">
    <a class="project-thumb" href="https://iwasakida.github.io/riglab/" target="_blank" rel="noopener noreferrer">
      <img src="{{ '/images/projects/riglab.png' | relative_url }}" alt="RIGLAB 3D ring-hook claw machine physics simulator interface" loading="lazy">
    </a>
    <div>
      <p class="entry-title">RIGLAB — Ring-Hook Claw Machine Physics &amp; RL Simulator</p>
      <p class="entry-desc">A browser-based 3D physics simulator and reinforcement learning lab for real-world ring-hook claw machines. Built with Three.js and Rapier3D (180 Hz), modeling variable-length wire winches, elastic hook flex, kinetic/static friction, O/D/triangle/oval rings, sloped boards, stop-lag tolerances, and 29 arcade presets. Includes a 25D Universal SAC policy exported for instant in-browser AI play, a live 3D optimal-aim target overlay, post-trial aim coaching, and quantitative strategy laws distilled across 12 machine patterns and all ring orientations.</p>
      <div class="entry-links">
        <a class="btn-link" href="https://iwasakida.github.io/riglab/" target="_blank" rel="noopener noreferrer">Live Demo</a>
        <a class="btn-link" href="https://github.com/iwasakida/riglab" target="_blank" rel="noopener noreferrer">GitHub</a>
        <a class="btn-link" href="https://github.com/iwasakida/riglab/blob/main/rl/STRATEGY_LAWS.md" target="_blank" rel="noopener noreferrer">Strategy Laws</a>
      </div>
    </div>
  </li>

  <li id="shogi-analyzer" class="project-entry">
    <a class="project-thumb" href="https://github.com/iwasakida/shogi-analyzer-public" target="_blank" rel="noopener noreferrer">
      <img src="{{ '/images/projects/shogi_analyzer.webp' | relative_url }}" alt="Shogi Analyzer game-record replay board with USI evaluation graph and candidate lines" loading="lazy">
    </a>
    <div>
      <p class="entry-title">Shogi Analyzer</p>
      <p class="entry-desc">A browser-based shogi analysis app for reviewing games with friends. Hosted on a single Mac so players can connect from desktop or mobile browsers. Supports game-record replay with USI engine evaluation graphs and candidate lines, branching variation study and sharing, automatic idle-time tsume-shogi puzzle composition, endgame practice, and 100-game strength reports.</p>
      <div class="entry-links">
        <a class="btn-link" href="https://github.com/iwasakida/shogi-analyzer-public" target="_blank" rel="noopener noreferrer">GitHub</a>
      </div>
    </div>
  </li>

  <li id="futari-kakeibo" class="project-entry">
    <a class="project-thumb" href="https://github.com/iwasakida/futari-kakeibo" target="_blank" rel="noopener noreferrer">
      <img src="{{ '/images/projects/futari_kakeibo.png' | relative_url }}" alt="Futari Kakeibo shared household budget dashboard showing assets, monthly balance, and settlement" loading="lazy">
    </a>
    <div>
      <p class="entry-title">Futari Kakeibo</p>
      <p class="entry-desc">A shared household budgeting web app for two people with mobile-friendly expense entry and offline sync. Supports custom split ratios with automatic settlement calculation, foreign-currency entry with exchange-rate estimates, recurring fixed-cost templates, a shared shopping list, and monthly income, expense, savings-rate, and asset charts.</p>
      <div class="entry-links">
        <a class="btn-link" href="https://github.com/iwasakida/futari-kakeibo" target="_blank" rel="noopener noreferrer">GitHub</a>
      </div>
    </div>
  </li>
</ul>
