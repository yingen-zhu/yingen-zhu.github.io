---
layout: default
title: Home
---

<style>
  :root {
    color-scheme: light;
  }
  body {
    margin: 0;
    font-family: Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    background: #f8f8f8;
    color: #111;
  }
  .profile-hero {
    display: grid;
    grid-template-columns: minmax(186px, 240px) 1fr;
    gap: 44px;
    align-items: start;
    padding: 30px 0 60px;
  }
  .profile-sidebar {
    position: sticky;
    top: 24px;
    align-self: start;
    display: grid;
    gap: 28px;
  }
  .profile-photo img {
    width: 100%;
    height: auto;
    border-radius: 0;
    box-shadow: 0 24px 60px rgba(17, 17, 17, 0.12);
    display: block;
  }
  .profile-summary {
    display: grid;
    gap: 6px;
  }
  .profile-name {
    margin: 0;
    font-size: 1.35rem;
    line-height: 1.2;
    font-weight: 700;
    color: #111;
  }
  .profile-role {
    margin: 0;
    font-size: 0.98rem;
    line-height: 1.4;
    font-weight: 400;
    color: #111;
  }
  .profile-role a {
    color: inherit;
    text-decoration: none;
  }
  .profile-location {
    margin: 0;
    color: #555;
    font-size: 0.98rem;
    display: inline-flex;
    align-items: center;
    gap: 8px;
  }
  .profile-location svg,
  .sidebar-link svg {
    width: 18px;
    height: 18px;
    flex-shrink: 0;
    color: #111;
    fill: currentColor;
  }
  .sidebar-links {
    display: grid;
    gap: 12px;
    padding: 0;
    margin: 0;
    list-style: none;
  }
  .sidebar-link {
    display: flex;
    align-items: center;
    gap: 12px;
    color: #111;
    text-decoration: none;
    font-size: 0.98rem;
    font-weight: 600;
  }
  .sidebar-link:hover {
    color: #0a3d91;
  }
  .sidebar-link:hover svg {
    color: #0a3d91;
  }
  .profile-copy .email-line {
    margin: 0 0 18px;
    color: #555;
    font-size: 0.98rem;
    display: inline-flex;
    align-items: center;
    gap: 8px;
  }
  .profile-copy p,
  .news-section p,
  .news-list {
    color: #333;
    line-height: 1.75;
  }
  main a {
    color: #2c7dff;
    text-decoration: none;
  }
  main a:hover,
  main a:focus {
    text-decoration: underline;
  }
  .profile-copy ul {
    list-style: none;
    padding: 0;
    margin: 0 0 28px;
    display: block;
    gap: 0;
  }
  .profile-copy li {
    position: relative;
    padding-left: 20px;
    color: #444;
  }
  .profile-copy li::before {
    content: "•";
    position: absolute;
    left: 0;
    top: 0;
    color: #111;
  }
  .profile-actions {
    display: flex;
    flex-wrap: wrap;
    gap: 16px;
    align-items: center;
    margin-bottom: 40px;
  }
  .button {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    padding: 14px 24px;
    border-radius: 12px;
    border: 1.5px solid #0a3d91;
    color: #0a3d91;
    font-weight: 700;
    transition: background 0.2s ease, transform 0.2s ease;
  }
  .button:hover {
    background: rgba(10, 61, 145, 0.1);
    transform: translateY(-1px);
  }
  .social-links {
    display: flex;
    gap: 12px;
  }
  .social-links a {
    width: 44px;
    height: 44px;
    border-radius: 12px;
    background: transparent;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    color: #111;
    transition: transform 0.2s ease, color 0.2s ease;
  }
  .social-links a svg {
    width: 20px;
    height: 20px;
  }
  .social-links a:hover {
    transform: translateY(-2px);
    color: #0a3d91;
  }
  .profile-main {
    min-width: 0;
  }
  .content-section {
    background: transparent;
    border-radius: 0;
    padding: 0;
    box-shadow: none;
    margin-top: 24px;
  }
  .section-title {
    margin: 0 0 16px;
    font-size: 1.1rem;
    font-weight: 700;
  }
  .news-list,
  .service-list {
    margin: 0;
    padding-left: 20px;
    color: #444;
    line-height: 1.35;
  }
  .news-list li + li,
  .service-list li + li {
    margin-top: 4px;
  }
  .news-scroll {
    max-height: var(--news-max-height, 320px);
    overflow-y: auto;
    scrollbar-gutter: stable;
    scrollbar-width: thin;
    scrollbar-color: #999 #eee;
    padding-right: 12px;
  }
  .news-scroll::-webkit-scrollbar {
    width: 8px;
  }
  .news-scroll::-webkit-scrollbar-track {
    background: #eee;
  }
  .news-scroll::-webkit-scrollbar-thumb {
    background: #999;
    border-radius: 4px;
  }
  .news-scroll:focus-visible {
    outline: 2px solid #2c7dff;
    outline-offset: 3px;
  }
  .section-content {
    color: #444;
    line-height: 1.6;
  }
  .section-content > :first-child { margin-top: 0; }
  .section-content > :last-child { margin-bottom: 0; }
  /* QR Code 样式 */
  .qr-code-container {
    display: block;
  }
  .qr-code-container img {
    width: 66.67%;
    height: auto;
    display: block;
  }
  @media (max-width: 900px) {
    .profile-hero {
      grid-template-columns: 1fr;
    }
    .profile-sidebar {
      position: relative;
      top: auto;
    }
  }
  @media (max-width: 640px) {
    .profile-hero {
      padding-left: 0;
      padding-right: 0;
    }
  }
</style>

<div class="profile-hero">
  <aside class="profile-sidebar">
    <div class="profile-photo">
      <img src="/assets/images/profile.JPG" alt="Yingen Zhu">
    </div>
    <div class="profile-summary">
      <p class="profile-name">Yingen Zhu</p>
      <p class="profile-role">PhD at NUS</p>
    </div>
    <div class="sidebar-links">
      <a class="sidebar-link" href="https://yingen-zhu.github.io/" target="_blank" rel="noopener">
        <svg viewBox="0 0 24 24" aria-hidden="true">
          <path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5a2.5 2.5 0 1 1 0-5 2.5 2.5 0 0 1 0 5z"/>
        </svg>
        <span>Singapore</span>
      </a>
      <a class="sidebar-link" href="/assets/documents/cv.pdf" target="_blank" rel="noopener">
        <svg viewBox="0 0 24 24" aria-hidden="true">
          <path d="M6 2h9l5 5v15a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2zm8 1.5V8h4.5L14 3.5zM8 12h8v1.5H8V12zm0 3h8v1.5H8V15zm0-6h5v1.5H8V9z"/>
        </svg>
        <span>CV</span>
      </a>
      <a class="sidebar-link" href="https://github.com/yingen-zhu" target="_blank" rel="noopener">
        <svg viewBox="0 0 16 16" aria-hidden="true">
          <path d="M8 0C3.58 0 0 3.58 0 8a8 8 0 0 0 5.47 7.59c.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.5-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82a7.6 7.6 0 0 1 4 0c1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.01 8.01 0 0 0 16 8c0-4.42-3.58-8-8-8Z"/>
        </svg>
        <span>GitHub</span>
      </a>
      <a class="sidebar-link" href="https://www.linkedin.com/in/yingen-zhu-80395b37a/" target="_blank" rel="noopener">
        <svg viewBox="0 0 24 24" aria-hidden="true">
          <path d="M6.94 8.5H3.56V20h3.38V8.5ZM5.25 3A2 2 0 1 0 5.3 7a2 2 0 0 0-.05-4ZM20.44 12.74c0-3.46-1.85-5.07-4.32-5.07-1.99 0-2.88 1.09-3.38 1.86V8.5H9.37c.04.68 0 11.5 0 11.5h3.37v-6.42c0-.34.02-.68.13-.92.27-.68.89-1.39 1.94-1.39 1.37 0 1.92 1.05 1.92 2.58V20h3.37l.34-7.26Z"/>
        </svg>
        <span>LinkedIn</span>
      </a>
      <a class="sidebar-link" href="https://scholar.google.com/citations?user=oDyHLIwAAAAJ&inst=3212728378801010220" target="_blank" rel="noopener">
        <svg viewBox="0 0 24 24" aria-hidden="true">
          <path d="M12 3 1 9l11 6 9-4.91V17h2V9L12 3Zm0 14L5.09 13.23 4 13.82V17l8 4 8-4v-3.18l-1.09-.59L12 17Z"/>
        </svg>
        <span>Google Scholar</span>
      </a>
      <a class="sidebar-link" href="mailto:yingen@u.nus.edu">
        <svg viewBox="0 0 24 24" aria-hidden="true">
          <path d="M20 4H4c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 4l-8 5-8-5V6l8 5 8-5v2z"/>
        </svg>
        <span>yingen@u.nus.edu</span>
      </a>
    </div>
    
    <!-- QR Code Section -->
    <div class="qr-code-container">
      <img src="https://api.qrserver.com/v1/create-qr-code/?size=240x240&data=https://yingen-zhu.github.io/" alt="QR Code">
    </div>
  </aside>

  <div class="profile-main">
    <p>I am a PhD student at <a href="https://www.nus.edu.sg/" target="_blank" rel="noopener">National University of Singapore</a>, working with <a href="https://www.irmandyw.com/" target="_blank" rel="noopener">Irmandy Wicaksono</a>. Previously, I conducted healthcare research under the supervision of Professor <a href="https://sites.google.com/site/rppgwenjin/" target="_blank" rel="noopener">Wenjin Wang</a>. I received my Master's degree in Electronic Science and Technology from Southern University of Science and Technology (<a href="https://www.sustech.edu.cn/en/" target="_blank" rel="noopener">SUSTech</a>) and Bachelor's degree in Electronic Information Engineering from Xiangtan University, respectively.</p>
    <p>My research interests:</p>
    <ul>
      <li>Mobile computing</li>
      <li>Wearable multimodal system</li>
      <li>Physical AI</li>
      <li>Human-computer interaction</li>
    </ul>
    <section class="content-section news-section" aria-labelledby="news-title">
      <h2 class="section-title" id="news-title">News</h2>
      <div class="news-scroll" tabindex="0" role="region" aria-label="News (scroll to read more)">
      <ul class="news-list">
        <li>[Present] 🤫 ... </li>
        <li>[2026.11] 📷 We further improved the Camera-SCG to make it more robust and easier to use (JBHI, IF=7.7) [<a href="https://ieeexplore.ieee.org/document/11790324" target="_blank" rel="noopener">PDF</a>].  </li>
        <li>[2026.10] 🏆 Ubicomp/ISWC Design Exhibition Award, Functional Category, 2026. [<a href="https://www.youtube.com/watch?v=m1bvY9ixw8o" target="_blank" rel="noopener">Video</a>].  </li>
        <li>[2026.08] 🩻 One more paper on Cardiac MRI is accepted by JBHI (IF=7.7) [<a href="https://ieeexplore.ieee.org/document/11657657" target="_blank" rel="noopener">PDF</a>].  </li>
        <li>[2026.07] 🏃‍♂️ I’m honored to be a student volunteer for UbiComp/ISWC 2026. Let’s meet in Shanghai this October [<a href="https://www.ubicomp.org/ubicomp-iswc-2026" target="_blank" rel="noopener">Link</a>]! </li>
        <li>[2026.07] 🫀 One paper on heart sound is accepted by JBHI (IF=7.7) [<a href="https://ieeexplore.ieee.org/document/11595741" target="_blank" rel="noopener">PDF</a>]. </li>
        <li>[2026.06] 🎇 One paper on Cardiac MRI is accepted by TBME (IF=4.4), the last project I fully involved in during my master's program [<a href="https://ieeexplore.ieee.org/document/11551360" target="_blank" rel="noopener">PDF</a>]. </li>
        <li>[2025.08] 🕵️ I started my PhD journey!</li>
      </ul>
      </div>
    </section>

    <section class="content-section service-section" aria-labelledby="service-title">
      <h2 class="section-title" id="service-title">Service</h2>
      <div class="service-scroll" tabindex="0" role="region" aria-label="Service (scroll to read more)">
      <ul class="service-list">
        <li>🤫 ... </li>
        <li>Conference reviewer: ICHEC.</li>
        <li>Journal reviewer: IEEE JBHI, IEEE IoT-J, IEEE Sensors Journal.</li>
      </ul>
      </div>
    </section>

    <!-- <section class="content-section" aria-labelledby="service-title">
      <h2 class="section-title" id="service-title">Service</h2>
      <div class="section-content">
        <ul class="service-list">
          <li>Conference reviewer: ICHEC.</li>
          <li>Journal reviewer: IEEE JBHI, IEEE IoT-J, IEEE Sensors Journal.</li>
        </ul>
      </div>
    </section>
    -->
    
    <!-- Copy this section below to add another module. Use a unique heading ID.
    <section class="content-section" aria-labelledby="new-section-title">
      <h2 class="section-title" id="new-section-title">Section Title</h2>
      <div class="section-content">
        <p>Add your content here.</p>
      </div>
    </section>
    -->
    
  </div>
</div>

<script>
  (() => {
    const main = document.querySelector('.profile-main');
    const sidebar = document.querySelector('.profile-sidebar');
    const qr = document.querySelector('.qr-code-container');
    const news = document.querySelector('.news-scroll');
    const desktop = window.matchMedia('(min-width: 901px)');
    if (!main || !sidebar || !qr || !news) return;

    function resizeNews() {
      if (!desktop.matches) {
        news.style.removeProperty('--news-max-height');
        return;
      }
      // Use the QR's position within the sidebar so sticky scrolling has no effect.
      const qrOffset = qr.getBoundingClientRect().top - sidebar.getBoundingClientRect().top;
      const newsOffset = news.getBoundingClientRect().top - main.getBoundingClientRect().top;
      const available = Math.max(0, Math.floor(qrOffset - newsOffset));
      news.style.setProperty('--news-max-height', Math.min(320, available) + 'px');
    }

    resizeNews();
    window.addEventListener('resize', resizeNews);
    window.addEventListener('load', resizeNews);
    if ('ResizeObserver' in window) {
      const observer = new ResizeObserver(resizeNews);
      observer.observe(sidebar);
      observer.observe(main);
    }
    if (document.fonts) document.fonts.ready.then(resizeNews);
  })();
</script>
