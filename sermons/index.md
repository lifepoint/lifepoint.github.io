---
layout: default
banner: Sermons
title: Sermons
published: true
---

<style>
  .sermons-podcast-links {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
    margin-bottom: 24px;
  }
  .cabin-content-inner .sermons-podcast-link,
  .cabin-content-inner .sermons-podcast-link:visited,
  .cabin-content-inner .sermons-podcast-link:hover {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    min-height: 44px;
    color: #bfaa7f;
    text-decoration: none;
  }
  .sermons-podcast-link:hover .sermons-podcast-label,
  .sermons-podcast-link:focus-visible .sermons-podcast-label {
    text-decoration: underline;
  }
  .sermons-podcast-label {
    color: #000;
  }
  .sermons-podcast-external {
    width: 14px;
    height: 14px;
    color: #000;
    flex-shrink: 0;
  }
  .sermons-podcast-link .social_spotify_square {
    font-size: 25px;
  }
</style>

<div class="sermons-podcast-links">
  <a class="sermons-podcast-link" href="{{ site.apple_podcasts }}" target="_blank" rel="noopener" aria-label="Apple Podcast (opens in a new tab)">
    {% include icons/apple-podcasts.svg %}
    <span class="sermons-podcast-label">Apple Podcast</span>
    <svg class="sermons-podcast-external" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><path d="M15 3h6v6M10 14 21 3M21 14v6a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1h6" /></svg>
  </a>
  <a class="sermons-podcast-link" href="{{ site.spotify }}" target="_blank" rel="noopener" aria-label="Spotify Podcast (opens in a new tab)">
    <span class="social_spotify_square" aria-hidden="true"></span>
    <span class="sermons-podcast-label">Spotify Podcast</span>
    <svg class="sermons-podcast-external" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><path d="M15 3h6v6M10 14 21 3M21 14v6a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1h6" /></svg>
  </a>
</div>

<div id='buzzsprout-large-player'></div><script type='text/javascript' charset='utf-8' src='https://www.buzzsprout.com/2191075.js?container_id=buzzsprout-large-player&player=large'></script>
