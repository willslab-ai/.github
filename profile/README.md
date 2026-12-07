[![Valuation software, AI tools and 3D avatars by Will Cunningham. Open Botlings Studio.](./assets/willslab-hero.svg)](https://willslab.ai/botlings/)

<p align="center">
  <a href="https://willslab.ai">WillsLab.ai</a> ·
  <a href="https://appraiserlab.ai">AppraiserLab ↗</a> ·
  <a href="https://willslab.ai/botlings/">Botlings Studio ↗</a> ·
  <a href="https://willslab.ai/marketslab/">MarketsLab ↗</a> ·
  <a href="https://willslab.ai/#games">Play the Arcade ↗</a> ·
  <a href="https://linkedin.com/in/cunninghamwill">LinkedIn ↗</a>
</p>
<p align="center">
  <img alt="Open source, MIT" src="https://img.shields.io/badge/open_source-MIT-2563eb?style=flat-square&amp;labelColor=0e1420">
  <img alt="Botlings core, 22.18 kB gzipped" src="https://img.shields.io/badge/%40botlings%2Fcore-22.18_kB_gzip-2563eb?style=flat-square&amp;labelColor=0e1420">
  <img alt="Zero WebGL" src="https://img.shields.io/badge/WebGL-zero-2563eb?style=flat-square&amp;labelColor=0e1420">
  <img alt="MarketsLab, 268 kB HTML" src="https://img.shields.io/badge/MarketsLab-268_kB_HTML-2563eb?style=flat-square&amp;labelColor=0e1420">
  <img alt="Botlings Arcade, three live games" src="https://img.shields.io/badge/Botlings_Arcade-3_live_games-2563eb?style=flat-square&amp;labelColor=0e1420">
</p>

## Flagship commercial build

[![AppraiserLab Studio Context connects appraiser judgment and coding agents to valuation workflows.](./assets/appraiserlab-preview.svg)](https://appraiserlab.ai)

**AppraiserLab** is valuation software for working real estate appraisers. Studio Context lets an appraiser and coding agents work from the same assignment evidence. The appraiser weighs that evidence and owns the valuation decision. I’m building AppraiserLab in public while keeping the commercial core private.

[Visit appraiserlab.ai ↗](https://appraiserlab.ai)

## Open-source releases

<table>
<tr>
<td width="50%" valign="top">
<a href="https://willslab.ai/botlings/"><img width="100%" alt="Five Botlings showing idle, happy, thinking, working and alert moods" src="./assets/botlings-moods.svg"></a>
<h3>Botlings</h3>
<p><strong>Live · v0.1 · MIT</strong></p>
<p>Give your app a 3D SVG character that follows the pointer, blinks and changes mood. Mix 12 shapes and 40 accessories, then take your look into the arcade with a shareable DNA string.</p>
<p>The published core is 22.18 kB gzipped. Install it directly or use the React and Web Component adapters.</p>
<p><code>npm install @botlings/core</code></p>
</td>
<td width="50%" valign="top">
<a href="https://willslab.ai/marketslab/"><img width="100%" alt="Illustrative market regression with a scatter plot and confidence band" src="./assets/marketslab-preview.svg"></a>
<h3>MarketsLab</h3>
<p><strong>Live · MIT</strong></p>
<p>Turn a CSV of property sales into a market trend. Fit a regression, check the coefficients with an independent Householder solver, and rank comparable sales with your own weights.</p>
<p>The offline workbench fits in one 268 kB HTML file. Your sales data stays on your device. Connect when you want USGS topo or aerial maps.</p>
</td>
</tr>
<tr>
<td><a href="https://willslab.ai/botlings/"><strong>Live studio ↗</strong></a> · <a href="https://github.com/willslab-ai/botlings">Repository</a> · <a href="https://www.npmjs.com/package/@botlings/core">npm</a></td>
<td><a href="https://willslab.ai/marketslab/"><strong>Live app ↗</strong></a> · <a href="https://github.com/willslab-ai/marketslab/releases/download/v1.0.0/marketslab.html">Download offline HTML ↓</a> · <a href="https://github.com/willslab-ai/marketslab">Repository</a></td>
</tr>
</table>

## Play the Botlings Arcade

<table>
<tr>
<td width="33%" valign="top">
<a href="https://willslab.ai/games/inside-job/"><img width="100%" src="./assets/arcade-inside-job.svg" alt="Two Botlings sneaking through a laser vault"></a>
<h3><a href="https://willslab.ai/games/inside-job/">Botlings: Inside Job ↗</a></h3>
<p>Trade replay links to pull off a two-player heist. In Room 3, decide whether to betray your partner.</p>
</td>
<td width="33%" valign="top">
<a href="https://willslab.ai/games/botling-survivor/"><img width="100%" src="./assets/arcade-survivor.svg" alt="A Botling surrounded by rivals in a radar arena"></a>
<h3><a href="https://willslab.ai/games/botling-survivor/">Botling Survivor ↗</a></h3>
<p>Steer your Botling through a 2½-minute arena with one thumb. Race the Daily Rival on the same seed.</p>
</td>
<td width="33%" valign="top">
<a href="https://willslab.ai/games/botling-drop/"><img width="100%" src="./assets/arcade-drop.svg" alt="Stacked Botlings under a falling crowned Botling"></a>
<h3><a href="https://willslab.ai/games/botling-drop/">Botling Drop ↗</a></h3>
<p>Drop matching Botlings to merge them through ten tiers. Pick your speed and play for the Crown.</p>
</td>
</tr>
</table>

## Give your page a Botling

Paste these two lines into an HTML page, then move your pointer.

```html
<script type="module" src="https://cdn.jsdelivr.net/npm/@botlings/web-component@0.1.0/dist/standalone.js"></script>
<botling-face dna="v1:squircle:gloss:es=round,c=2563eb" size="96"></botling-face>
```

## Open-source pipeline

| Project | Where it stands |
| --- | --- |
| Hermes Mods | Launching soon. Agent-installable mods for Hermes Desktop add 3D avatars, Lucide icons, user bubble colors and desktop voice controls. |
| LifeLab | Public repo planned. A self-hosted health and life tracker that keeps personal records on your own server. |
| Secure Document Signing Utility | In packaging. A standalone, self-hosted PDF signing engine extracted from AppraiserLab. |

## Will Cunningham

I’m a Bay Area real estate appraiser building AppraiserLab and open-source tools through collaboration with coding agents. At Sony Pictures Imageworks, I worked on procedural networks and led development of crowd-simulation pipelines. I teach practical AI workflows through BAAM and Appraisal Institute workshops.
