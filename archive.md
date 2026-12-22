---
title: Archive
---

# Recitals

## Undergraduate

### 2026 - The Last Dance
<img src ="./assets/images/2026 Recital Poster.jpg" alt="2026 Recital Poster - The Last Dance"/>
<a href="assets/docs/Jobert Leong Recital 2026.pdf">Recital Programme</a>

### 2025 - Atlantic Zephyrs
<img src ="./assets/images/2025 Recital Poster.JPG" alt="2025 Recital Poster - Atlantic Zephyrs"/>
<a href="assets/docs/Jobert Leong Recital 2025.pdf">Recital Programme</a>

## External Reviews
<a href="https://www.classicalsource.com/cd/a-hip-old-world-eroica-from-minasi-ensemble-resonanz/">Classical Source: A HIP, Old-World Eroica from Minasi & Ensemble Resonanz</a>

<a href="https://www.classicalsource.com/cd/angels-and-devils-angela-hewitt-plays-scarlatti-vol-3-on-hi-res-download-and-lp/">Classical Source: Angels and Devils: Angela Hewitt Plays Scarlatti Vol. 3 on Hi-res Download and LP</a>

<a href="https://www.classicalsource.com/concert/royal-northern-college-of-music-tchaikovskys-eugene-onegin/">Classical Source: Royal Northern College of Music – Tchaikovsky’s Eugene Onegin</a>

# Miscellaneous
[Vote Jobert - Jobert for MUSA President](/archive/vote.html)

[Archive Test](/archive/arch_test.html)

<a href="archive/folder_arch_test.html">Folder Archive Test</a>

# Blog
<ul>
  {% for post in site.posts %}
    <li>
      <a href="{{ post.url }}">{{ post.date | date: "%Y %B %e" }} - {{ post.title }}</a>
    </li>
  {% endfor %}
</ul>
