[![From Hollywood crowds to coding agents. Open Will Cunningham’s live Botlings Studio.](./assets/willslab-hero.svg)](https://willslab.ai/botlings/)

<p align="center">
  <a href="https://willslab.ai">WillsLab.ai</a> ·
  <a href="https://willslab.ai/botlings/">Open Botlings Studio ↗</a> ·
  <a href="https://willslab.ai/marketslab/">Try MarketsLab ↗</a> ·
  <a href="https://willslab.ai/#games">Play the arcade ↗</a> ·
  <a href="https://linkedin.com/in/cunninghamwill">LinkedIn ↗</a>
</p>
<p align="center">
  <img alt="MIT open source" src="https://img.shields.io/badge/open_source-MIT-2563eb?style=flat-square&amp;labelColor=0e1420">
  <img alt="Botlings core, about 22 kB gzipped" src="https://img.shields.io/badge/%40botlings%2Fcore-~22_kB_gzip-2563eb?style=flat-square&amp;labelColor=0e1420">
  <img alt="Zero WebGL" src="https://img.shields.io/badge/WebGL-zero-2563eb?style=flat-square&amp;labelColor=0e1420">
  <img alt="MarketsLab, single-file HTML" src="https://img.shields.io/badge/MarketsLab-single--file_HTML-2563eb?style=flat-square&amp;labelColor=0e1420">
  <img alt="Bay Area, California" src="https://img.shields.io/badge/Bay_Area-CA-2563eb?style=flat-square&amp;labelColor=0e1420">
</p>

## Open-source releases

<table>
<tr>
<td width="50%" valign="top">
<h3>Botlings</h3>
<p><strong>Live · v0.1 · MIT</strong></p>
<a href="https://willslab.ai/botlings/"><img alt="Botlings expressing different moods" src="https://raw.githubusercontent.com/willslab-ai/botlings/main/docs/assets/moods-showcase.svg"></a>
<p>Build a little 3D character that follows your pointer, blinks and changes mood. A shareable DNA string carries its look between the studio, your app and the arcade.</p>
<p>The spherical eye tracking runs in SVG. The core is about 22 kB gzipped, with <code>@botlings/react</code> and <code>@botlings/web-component</code> adapters for interactive apps.</p>
<p><code>npm install @botlings/core</code></p>
<p><a href="https://willslab.ai/botlings/"><strong>Live studio ↗</strong></a> · <a href="https://github.com/willslab-ai/botlings">Repository</a> · <a href="https://www.npmjs.com/package/@botlings/core">npm</a></p>
</td>
<td width="50%" valign="top">
<h3>MarketsLab</h3>
<p><strong>Live · MIT</strong></p>
<p>Turn a CSV of property sales into a market trend you can inspect. Fit a regression, check the coefficients with an independent Householder solver, and rank comparable sales with your own weights.</p>
<p>The whole workbench fits in one 268 kB HTML file. Sales stay on your device. Work offline, or connect to bring in USGS topo and aerial maps.</p>
<p><a href="https://willslab.ai/marketslab/"><strong>Live app ↗</strong></a> · <a href="https://github.com/willslab-ai/marketslab/releases/download/v1.0.0/marketslab.html">Download offline HTML ↓</a> · <a href="https://github.com/willslab-ai/marketslab">Repository</a></p>
</td>
</tr>
</table>

## Play the Botlings Arcade

| [Botlings: Inside Job ↗](https://willslab.ai/games/inside-job/) | [Botling Survivor ↗](https://willslab.ai/games/botling-survivor/) | [Botling Drop ↗](https://willslab.ai/games/botling-drop/) |
| --- | --- | --- |
| Run an asynchronous two-player heist by trading replay links. In Room 3, decide whether to betray your partner. | Bring your own Botling into a 2½-minute, one-thumb arena. Race the Daily Rival on the same seed. | Drop and merge ten tiers of Botlings. Pick one of four speeds and play for the Crown. |

## Give your page a Botling

Paste these three lines into an HTML page, then move your pointer.

```html
<script type="module" src="https://cdn.jsdelivr.net/npm/@botlings/web-component@0.1.0/dist/standalone.js"></script>
<botling-face dna="v1:squircle:gloss:es=round,c=2563eb" size="96">
</botling-face>
```

## On the workbench

| Project | Where it stands |
| --- | --- |
| [AppraiserLab](https://appraiserlab.ai) | Commercial software for working real estate appraisers. Studio Context brings the appraiser and coding agents together around the same assignment. The core is private. |
| Hermes Mods | Launching soon. Agent-installable mods for Hermes Desktop add 3D bot avatars, Lucide icons, user bubble colors and desktop voice controls. |
| LifeLab | Public repo planned. A self-hosted health and life tracker that keeps personal records on your own server. |
| Secure Document Signing Utility | In packaging. A standalone, self-hosted PDF signing engine extracted from AppraiserLab. |

## Will Cunningham

I built crowd simulations for Hollywood movies and led crowd-pipeline development at Sony Pictures Imageworks. Today I’m a working real estate appraiser in the Bay Area. I build tools through collaboration with coding agents and teach practical AI workflows through BAAM and Appraisal Institute workshops.
