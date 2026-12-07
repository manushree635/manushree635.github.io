---
layout: page
permalink: /publications/
title: publications
years: [2026, 2025, 2024, 2023, 2022, 2021]
nav: true
show_title: true
---

<div class="publications">

  <div class="pub-intro">
    <p>
      Research on generative models, multimodal learning, and human-centred evaluation of LLMs.
      <span class="pub-intro-note">* denotes equal contribution.</span>
    </p>
    <a class="pub-scholar" href="https://scholar.google.com/citations?user=-PdDL2EAAAAJ&amp;hl=en&amp;sortby=pubdate">
      <i class="ai ai-google-scholar"></i> Google Scholar
    </a>
  </div>

  <div class="pub-filters" role="group" aria-label="Filter publications">
    <button type="button" class="pub-filter active" data-filter="all">All <span class="count"></span></button>
    <button type="button" class="pub-filter" data-filter="conference">Conference <span class="count"></span></button>
    <button type="button" class="pub-filter" data-filter="workshop">Workshop <span class="count"></span></button>
    <button type="button" class="pub-filter" data-filter="preprint">Preprint <span class="count"></span></button>
    <button type="button" class="pub-filter" data-filter="thesis">Thesis <span class="count"></span></button>
  </div>

{% for y in page.years %}
  <section class="pub-year" data-year="{{ y }}">
    <h2 class="year">{{ y }}</h2>
    {% bibliography -f papers -q @*[year={{y}}]* %}
  </section>
{% endfor %}

</div>

<script>
(function () {
  var pubs = Array.prototype.slice.call(document.querySelectorAll('.publications .pub'));
  var buttons = document.querySelectorAll('.pub-filter');

  buttons.forEach(function (btn) {
    var f = btn.getAttribute('data-filter');
    var n = pubs.filter(function (p) { return f === 'all' || p.dataset.category === f; }).length;
    btn.querySelector('.count').textContent = n;
    if (n === 0) btn.hidden = true;

    btn.addEventListener('click', function () {
      buttons.forEach(function (b) { b.classList.remove('active'); });
      btn.classList.add('active');
      pubs.forEach(function (p) {
        p.closest('li').hidden = !(f === 'all' || p.dataset.category === f);
      });
      document.querySelectorAll('.pub-year').forEach(function (sec) {
        sec.hidden = !sec.querySelector('li:not([hidden])');
      });
    });
  });
})();
</script>
