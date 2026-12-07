---
layout: single
title: "Kingshot Bear Hunt March Calculator"
permalink: /kingshot/
author_profile: false
---

<style>
  #ks label { display: inline-block; min-width: 9em; margin: .2em 0; }
  #ks input { width: 8em; }
  #ks table { width: auto; }
  #ks td, #ks th { text-align: right; }
</style>

<div id="ks">
  <p>Enter your numbers in thousands (K), e.g. <code>148</code> means 148,000. The table below updates as you type.</p>
  <h3>Step 1: Your troops</h3>
  <p>
    <label>Infantry (K)</label><input id="t0" type="number" step="any" min="0" value="0"><br>
    <label>Cavalry (K)</label><input id="t1" type="number" step="any" min="0" value="0"><br>
    <label>Archers (K)</label><input id="t2" type="number" step="any" min="0" value="0">
  </p>
  <h3>Step 2: Join marches</h3>
  <p>
    <label>Join marches</label><input id="n" type="number" min="0" value="6"><br>
    <label>March cap (K)</label><input id="cap" type="number" step="any" min="1" value="100">
  </p>
  <h3>Step 3: Your own rally</h3>
  <p>
    <label>Deployment Capacity (K)</label><input id="rs" type="number" step="any" min="0" value="0"><br>
    <small>Max troops your own rally can take. Join marches are filled first; the rally gets what is left.</small>
  </p>
  <h3>Step 4: Troop ratio (optional)</h3>
  <p>
    <label>Ratio % (I / C / A)</label>
    <input id="r0" type="number" min="0" value="10" style="width:4em">
    <input id="r1" type="number" min="0" value="10" style="width:4em">
    <input id="r2" type="number" min="0" value="80" style="width:4em"><br>
    <small>If a troop type runs short, the gap is filled with archers, then cavalry, then infantry.</small>
  </p>
  <h3>Result</h3>
  <div id="out"></div>
</div>

<script>
// Join marches are identical: each gets T = min(cap, total/n) troops, split by ratio.
// Shortfall of a type goes archers > cavalry > infantry. Leftovers feed the rally march
// (same logic, limited to the deployment capacity).
function plan(troops, n, cap, ratio, rallySize) {
  const left = troops.slice(), marches = [];
  if (n > 0 && cap > 0) {
    const sum = ratio.reduce((a, b) => a + b, 0) || 1;
    const T = Math.min(cap, Math.floor(left.reduce((a, b) => a + b, 0) / n));
    const arc = Math.round(T * ratio[2] / sum), cav = Math.round(T * ratio[1] / sum);
    const want = [T - arc - cav, cav, arc].map(x => x * n);
    const take = want.map((w, k) => Math.min(w, left[k]));
    take.forEach((v, k) => left[k] -= v);
    let free = T * n - take[0] - take[1] - take[2];
    for (const k of [2, 1, 0]) { const v = Math.min(free, left[k]); take[k] += v; left[k] -= v; free -= v; }
    // identical marches; the few troops that don't divide evenly stay in left
    const one = take.map(t => Math.floor(t / n));
    take.forEach((t, k) => left[k] += t - one[k] * n);
    for (let i = 0; i < n; i++) marches.push(one);
  }
  const r = rallySize ? plan(left, 1, rallySize, ratio) : { marches: [[0, 0, 0]], unused: left };
  return { marches, rally: r.marches[0], unused: r.unused };
}

const $ = id => document.getElementById(id);
function render() {
  const v = id => Math.max(0, Math.round(+$(id).value * 1000) || 0);
  const pct = id => Math.max(0, +$(id).value || 0);
  const troops = [v('t0'), v('t1'), v('t2')];
  const cap = v('cap'), n = Math.floor(pct('n')), ratio = [pct('r0'), pct('r1'), pct('r2')];
  if (!cap) { $('out').innerHTML = '<p>Enter a march cap.</p>'; return; }
  const { marches, rally, unused } = plan(troops, n, cap, ratio, v('rs'));
  const k = x => x.toLocaleString();
  const row = (name, m) => `<tr><td>${name}</td>${m.map(x => `<td>${k(x)}</td>`).join('')}<td>${k(m[0] + m[1] + m[2])}</td></tr>`;
  $('out').innerHTML = '<table><tr><th></th><th>Infantry</th><th>Cavalry</th><th>Archers</th><th>Total</th></tr>' +
    (n ? row('Join Rally (each × ' + n + ')', marches[0]) : '') + row('Own Rally', rally) + row('Unused', unused) + '</table>';
}
document.querySelectorAll('#ks input').forEach(e => e.addEventListener('input', render));
render();
</script>
