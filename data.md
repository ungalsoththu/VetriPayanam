---
layout: default
title: Numbers & Data
permalink: /data/
---

<div class="kicker">Metrics</div>
<h1>Numbers &amp; Data</h1>
<p class="lede">Every hard number this desk has verified about the scheme, as a living table. Rendered live from <a href="https://github.com/ungalsoththu/VetriPayanam/blob/main/data/metrics.csv">data/metrics.csv</a> — the daily watch agent appends rows, and this page reflects them on its next build.</p>

<p class="note"><b>Read this before quoting a ridership figure:</b> three numbers circulate — <b>84.32 lakh/day</b> (pre-launch projection), <b>89.99 lakh/day</b (Transport Dept PR 947, 30 Oct — daily average), and <b>~90 lakh/day</b reported by TNIE (24 Dec, described as counting repeat trips). They are not interchangeable. Fleet: 12,695 of 19,413 (PR 947) vs 12,692 of 18,413 announced at launch. Reconciliation and labels: <a href="{{ '/90-days/' | relative_url }}">Three Months In — the day-88 scorecard</a>.</p>

<div id="metrics"><p class="note">Loading metrics…</p></div>
<p class="note">Phases: <b>vidiyal</b> = DMK-era scheme (2021–) · <b>vetri</b> = expanded Magalir Vetri Payanam (Oct 2026–) · <b>context</b> = scheme-adjacent operational figures. Claims vs verified figures are labelled in the note column.</p>

<script>
fetch('https://raw.githubusercontent.com/ungalsoththu/VetriPayanam/main/data/metrics.csv')
  .then(r => r.ok ? r.text() : Promise.reject(r.status))
  .then(t => {
    const rows = t.trim().split('\n').map(l => l.match(/("([^\"]|"")*"|[^,]*)(,|$)/g).map(c => c.replace(/,$/,'').replace(/^\"|\"$/g,'').replace(/\"\"/g,'"')));
    const head = rows.shift();
    const el = document.getElementById('metrics');
    const table = document.createElement('table');
    table.innerHTML = '<thead><tr>' + head.map(h => '<th>' + h + '</th>').join('') + '</tr></thead><tbody>' +
      rows.map(r => '<tr>' + r.map(c => {
        const v = c.replace(/&/g,'&amp;').replace(/</g,'&lt;');
        return /^https?:\/\//.test(c) ? '<td><a href="' + c + '" target="_blank" rel="noopener">source</a></td>' : '<td>' + v + '</td>';
      }).join('') + '</tr>').join('') + '</tbody>';
    el.innerHTML = ''; el.appendChild(table);
  })
  .catch(() => { document.getElementById('metrics').innerHTML = '<p class="note">Couldn\u2019t load metrics right now — see the <a href="https://github.com/ungalsoththu/VetriPayanam/blob/main/data/metrics.csv">CSV on GitHub</a>.</p>'; });
</script>
