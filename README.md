# HealthBridge – HackPrinceton

A self-contained HTML slide deck presenting **HealthBridge**, a WhatsApp-based health navigation assistant: grounded, multilingual, and action-oriented. The deck covers the problem, target audience, product features, demo flow, five-layer architecture (deterministic safety/routing, Gemma 3 multimodal extraction, RxNorm/openFDA grounding, K2 Think V2 reasoning, response + action), safety and privacy guardrails, infrastructure, and differentiation.

13 slides, one file, no build step, no dependencies beyond a web browser.

## Viewing

Open [`index.html`](index.html) directly in a browser (double-click it, or run `start index.html` on Windows / `open index.html` on macOS).

- No server, install, or build is required.
- The deck loads the **Syne**, **Instrument Serif**, and **Geist** fonts from Google Fonts, so an internet connection is needed for the intended typography. Offline, it falls back to system fonts and still works.
- All graphics are inline SVG or emoji; there are no external images or local assets.

## Controls

| Action | Input |
| --- | --- |
| Next slide | `Space`, `→`, `↓`, or the right arrow button |
| Previous slide | `←`, `↑`, or the left arrow button |
| First slide | `Home` |
| Last slide | `End` |
| Jump to slide | Click a dot in the right-hand nav |
| Next / previous (touch) | Swipe left / right |

Each slide includes a small italic speaker cue near the bottom-left, plus on-slide disclaimers noting that HealthBridge is decision-support and does not diagnose or replace a licensed provider.

## Credits

- Created by Preshak Bhattarai for the HackPrinceton 2025 demo.
- Built with vanilla HTML, CSS, and JavaScript; fonts served by Google Fonts.

## License

[MIT](LICENSE) © 2026 Preshak Bhattarai
