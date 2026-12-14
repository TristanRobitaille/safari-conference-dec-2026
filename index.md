---
layout: default
---

<!-- Navigation Bar -->
<nav class="nav-bar">
  <a href="#" class="nav-brand"><img class="nav-logo" src="{{ '/assets/images/safari-logo.png' | relative_url }}" alt="SAFARI Research Group"><span class="nav-brand-text">Conference 2026</span></a>
  <div class="nav-links">
    <a href="#about">About</a>
    <a href="#speakers">Speakers</a>
    <a href="#agenda">Agenda</a>
    <a href="#livestream">Livestream</a>
    <a href="#venue">Venue</a>
    <a href="#organizers">Organizers</a>
  </div>
</nav>

<!-- Hero Section -->
<div class="hero-section">
  <div class="hero-date">DECEMBER 14–15, 2026</div>
  <h1 class="hero-title">2nd SAFARI Conference</h1>
  <h2 class="hero-subtitle">Former SAFARI researchers and guests from<br/>academia and industry share their latest research</h2>
  <p class="hero-conference">Hosted by the SAFARI Research Group</p>
  <p class="hero-location">ETH Zürich, Switzerland &nbsp;·&nbsp; In person and livestreamed</p>
  <div class="hero-buttons">
    <a href="#speakers" class="btn btn-primary">Speakers</a>
    <a href="https://safari.ethz.ch/" class="btn btn-secondary" target="_blank">SAFARI Research Group</a>
  </div>
</div>

---

## About {#about}

The SAFARI Conference is a two-day workshop where former and current SAFARI researchers, as well as invited guests, will share their cutting-edge research in critical domains, including but not limited to <span class="emph-nobreak">memory robustness</span>, <span class="emph-nobreak">processing-in-memory</span> and <span class="emph-nobreak">storage systems</span>, their intersection with <span class="emph-nobreak">AI applications and accelerators</span>, as well as <span class="emph-nobreak">health analytics</span>. This year, we also welcome speakers from industry, including IBM, Meta, NVIDIA, AMD, Huawei Research Zurich, Google and more!

The workshop is held in person at ETH Zürich and livestreamed online. Join us in person* or online to learn, share, and contribute to shaping the future of computer architecture, data-centric systems, and specialized architectures for AI and health analytics.

*We have limited seating, but please feel free to show up and see if we have space! If not you can still join online. 

<div class="key-dates-section">
  <div class="key-date-row">
    <span class="key-date-label">Day 1 &nbsp;·&nbsp; Monday, December 14, 2026</span>
    <span class="key-date-value">ETH Zürich, HG F 26.1</span>
  </div>
  <div class="key-date-row">
    <span class="key-date-label">Day 2 &nbsp;·&nbsp; Tuesday, December 15, 2026</span>
    <span class="key-date-value">ETH Zürich, HG F 26.3</span>
  </div>
</div>

Missed the first edition? See the <a href="https://events.safari.ethz.ch/SafariConference25/" target="_blank">1st SAFARI Conference (2025)</a> for talks, slides, and recordings.

---

## Speakers {#speakers}

We are adding talk details as speakers send them, so check back for more.

<!-- Speaker entries live in _data/speakers.yml (card markup: _includes/speaker-card.html).
     Keynote speakers come first, then speakers with talk details, then those marked `coming_soon: true`. -->
{% assign speakers_keynote = site.data.speakers | where_exp: "s", "s.keynote == true" %}
{% assign speakers_regular = site.data.speakers | where_exp: "s", "s.keynote != true" %}
{% assign speakers_ready = speakers_regular | where_exp: "s", "s.coming_soon != true" %}
{% assign speakers_pending = speakers_regular | where_exp: "s", "s.coming_soon == true" %}
{% assign speakers_ordered = speakers_keynote | concat: speakers_ready | concat: speakers_pending %}
<div class="speakers-section">
{% for speaker in speakers_ordered %}
{% include speaker-card.html %}
{% endfor %}
</div>

---

## Agenda {#agenda}

<!-- The agenda lives in _data/schedule.yml (markup: _includes/agenda.html). -->
{% include agenda.html %}

---

## Livestream {#livestream}

<div class="livestream-section">
  <h3>🔴 Can't attend in person? Join us live!</h3>
  <p>The talks will be livestreamed on YouTube, and recordings will be available afterwards.</p>

  <h4>Day 1 · Monday, December 14</h4>
  <iframe
    src="https://www.youtube.com/embed/N0GVf0iOVSY"
    title="2nd SAFARI Conference 2026 livestream, Day 1"
    style="width: 100%; aspect-ratio: 16 / 9; border: 0;"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen></iframe>
  <p>Watch Day 1 on YouTube: <a href="https://www.youtube.com/live/N0GVf0iOVSY" target="_blank">https://www.youtube.com/live/N0GVf0iOVSY</a></p>

  <h4>Day 2 · Tuesday, December 15</h4>
  <iframe
    src="https://www.youtube.com/embed/bavYMMVFkEs"
    title="2nd SAFARI Conference 2026 livestream, Day 2"
    style="width: 100%; aspect-ratio: 16 / 9; border: 0;"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen></iframe>
  <p>Watch Day 2 on YouTube: <a href="https://www.youtube.com/live/bavYMMVFkEs" target="_blank">https://www.youtube.com/live/bavYMMVFkEs</a></p>
</div>

---

## Venue {#venue}

<div class="event-grid">
  <div class="event-info">
    <h3>ETH Zürich, Main Building (HG)</h3>
    <p><strong>Rämistrasse 101, 8092 Zürich, Switzerland</strong></p>
    <p><strong>Day 1</strong> (Monday, December 14): room <strong>HG F 26.1</strong></p>
    <p><strong>Day 2</strong> (Tuesday, December 15): room <strong>HG F 26.3</strong></p>
    <p>Both rooms are on floor F of the ETH Zürich Main Building, in the city centre.</p>
    <p>Enter through the main doors of the HG (floor E) and take the first set of stairs on your right, just past the information desk.</p>
    <p><a href="{{ '/assets/files/HG-floor-plan-E-F.pdf' | relative_url }}" target="_blank" rel="noopener"><strong>Floor plan (PDF)</strong></a>: the way from the main entrance on floor E to the conference rooms on floor F.</p>
  </div>
  <div class="event-map">
    <iframe src="https://www.google.com/maps?q=ETH%20Z%C3%BCrich%20Hauptgeb%C3%A4ude%2C%20R%C3%A4mistrasse%20101%2C%208092%20Z%C3%BCrich&output=embed" width="600" height="450" style="border:0;" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
  </div>
</div>

---

## Organizers {#organizers}

<!-- TODO: add the rest of the 2026 organizing team (same card format as below). -->
<div class="organizers-section">

<div class="organizer-item">
  <div class="organizer-photo">
    <img src="https://people.inf.ethz.ch/omutlu/img/OnurMutlu_eth.jpg" alt="Prof. Onur Mutlu">
  </div>
  <div class="organizer-info">
    <h4><a href="https://onurmutlu.org" target="_blank">Professor Onur Mutlu</a></h4>
    <div class="organizer-affiliation">ETH Zürich</div>
    <p class="organizer-bio">Onur Mutlu is a Professor of Computer Science at ETH Zurich. He previously held the William D. and Nancy W. Strecker Early Career Professorship at Carnegie Mellon University. His research interests are in computer architecture, computing systems, hardware security, memory & storage systems, and bioinformatics, with a major focus on designing fundamentally energy-efficient, high-performance, and robust computing systems. Many techniques he, with his group and collaborators, has invented over the years have largely influenced industry and have been employed in commercial microprocessors and memory & storage systems used by billions of people. He obtained his PhD and MS in ECE from the University of Texas at Austin and BS degrees in Computer Engineering and Psychology from the University of Michigan, Ann Arbor. He started the Computer Architecture Group at Microsoft Research (2006-2009), and held product, research and visiting positions at Intel Corporation, Advanced Micro Devices, VMware, Google, and Stanford University. He received various a honors for his impactful research, including the 2025 IEEE Computer Society Harry H. Goode Memorial Award, 2024 IFIP Jean-Claude Laprie Award in Dependable Computing, 2021 IEEE High Performance Computer Architecture Conference Test of Time Award, 2022 Persistent Impact Prize of the Non-Volatile Memory Systems Workshop, 2019 ACM SIGARCH Maurice Wilkes Award, 2023 Huawei OlympusMons Award in Storage Systems, and dozens of best paper, “Top Pick” paper, and Distinguished Artifact recognitions at various leading computer systems, architecture, and security venues. He is an AAAS Fellow, ACM Fellow, IEEE Fellow, and an elected member of the Academy of Europe. He has supervised 27 PhD graduates, many of whom received major dissertation & other awards, more than 20 postdoctoral trainees, and more than 70 Master’s and Bachelor’s students. For more information, please see his webpage at https://onurmutlu.org.
</p>
    <div class="organizer-email">📧 <a href="mailto:omutlu@gmail.com">omutlu@gmail.com</a></div>
  </div>
</div>

</div>

---

## Contact {#contact}

<div class="contact-section">
  <!-- TODO: add a contact email for conference questions. -->
  <p><strong>SAFARI Research Group:</strong> <a href="https://safari.ethz.ch/" target="_blank">safari.ethz.ch</a></p>
</div>

---

<div class="footer-section">
  <p><b>2nd SAFARI Conference 2026</b> | December 14–15, 2026</p>
  <p>Hosted by the <a href="https://safari.ethz.ch/" target="_blank">SAFARI Research Group</a> | ETH Zürich, Switzerland</p>
</div>
