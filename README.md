# Paper-Demos

Interactive companions for peer-reviewed publications by **Rubén M. Romero**
([rudimirz.com](https://rudimirz.com)). Each subfolder contains a self-contained
single-page web demonstration that lets readers reproduce, stress-test, or
extend a key methodological component of the corresponding paper.

| Demo | Paper | Live link |
|---|---|---|
| [`wilcoxon/`](./wilcoxon/) | Romero et al. (2026) — *Constraints on the interpretation of atmospheric potential gradient anomalies associated with earthquakes* | https://rudimirz.com/demo/wilcoxon/ |

## Design principles

- **Self-contained HTML.** No build step, no server, no installation. Each demo is one `index.html` that runs in any modern browser.
- **External libraries via CDN.** Plotly.js, MathJax, etc. are loaded from public CDNs.
- **No tracking.** No analytics, no cookies.
- **Reproducible parameters.** Every simulator exposes a random seed so users can replicate any displayed result.

## Citing

Each release is archived on Zenodo with a persistent DOI; please cite the
specific paper and the demo together. See the README in each subfolder for the
exact citation strings.

## License

Code and content are released under the [MIT License](./LICENSE), unless a
specific subfolder declares otherwise.

## Author

Rubén Mauricio Romero Ramírez — Center for Radio Astronomy and Astrophysics
Mackenzie (CRAAM), São Paulo, Brazil.
Web: [rudimirz.com](https://rudimirz.com) · GitHub: [@rudimirz](https://github.com/rudimirz)
