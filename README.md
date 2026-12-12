<!-- Hero banner: edit hero.svg to set your name and tagline -->
<p align="center">
  <img src="./hero.svg" alt="Ayesha Khan, AI Engineer" width="100%" />
</p>

<!-- Animated colour bar -->
<p align="center">
  <svg width="800" height="70" viewBox="0 0 800 70">
    <defs>
      <linearGradient id="grad1" x1="0%" y1="0%" x2="100%" y2="0%">
        <stop offset="0%" stop-color="#ff6a00">
          <animate attributeName="stop-color" values="#ff6a00;#ffd319;#00d4ff;#ff6a00" dur="8s" repeatCount="indefinite"/>
        </stop>
        <stop offset="100%" stop-color="#ffd319">
          <animate attributeName="stop-color" values="#ffd319;#00d4ff;#ff6a00;#ffd319" dur="8s" repeatCount="indefinite"/>
        </stop>
      </linearGradient>
    </defs>
    <rect x="0" y="30" width="800" height="10" rx="5" fill="url(#grad1)">
      <animate attributeName="y" values="15;30;15" dur="5s" repeatCount="indefinite"/>
    </rect>
    <circle r="6" fill="#ffffff">
      <animate attributeName="cx" values="0;800;0" dur="6s" repeatCount="indefinite"/>
      <animate attributeName="cy" values="35;20;35" dur="6s" repeatCount="indefinite"/>
    </circle>
  </svg>
</p>

<!-- Pac-Man animation (replaces the snake) -->
<p align="center">
  <img src="./pacman.svg" alt="Pac-Man eating dots while four ghosts chase him" width="100%" />
</p>
