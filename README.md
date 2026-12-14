# Therma Mesa

<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.0.0-rc.3/dist/crests/therma-mesa-512.png" alt="Therma Mesa crest" width="72">

The Colorado Startups region for Durango, Bayfield, Ignacio, Florida Mesa, Animas Valley, San Juan Basin, and Pagosa Springs.

[![Map of Therma Mesa](https://coloradostartups.org/maps/therma-mesa.svg)](https://coloradostartups.org/regions/therma-mesa/)

## Region at a glance

| Metric | Value | Link |
| --- | --- | --- |
| Footprint | 98 sq mi (1.03x Silicon Valley, 21.8 mi span, 8 corridors; live in `coloradostartups.org/data/regions.json`) | [coloradostartups.org/regions/therma-mesa/](https://coloradostartups.org/regions/therma-mesa/) |
| Core cities | Durango, Bayfield, Ignacio | [Map view](https://thermamesa.co/map/) |
| Corridor and nearby | Florida Mesa, Animas Valley, San Juan Basin, Pagosa Springs, Telluride | [Board #26](https://github.com/orgs/Colorado-Startups/projects/26) |
| Website | `thermamesa.co` | [https://thermamesa.co](https://thermamesa.co) |
| Site runtime | Shared `@cs/region` compiler | [website/sites/therma-mesa](https://github.com/Colorado-Startups/website/tree/main/sites/therma-mesa) |
| MCP endpoint | `/mcp` (Streamable HTTP) | [https://thermamesa.co/ai/](https://thermamesa.co/ai/) |
| Project board | Board #26 | [Colorado Startups Project #26](https://github.com/orgs/Colorado-Startups/projects/26) |
| Prism palette | Light-only `#75E07C` + `#001970` navy floor | [Brand guide](https://colorado-startups.github.io/brand/) |
| License | `CC0-1.0` | [LICENSE](LICENSE) |

## Data and site pipeline

```mermaid
flowchart LR
  TM["Colorado-Startups/therma-mesa<br/>Doctrine &amp; data/"] --> Web["Colorado-Startups/website<br/>region/ + sites/therma-mesa/"]
  Hubs["6 Data Hubs + D1"] --> Web
  Web --> CI["deploy-gate + Workers"]
  CI --> SITE["thermamesa.co + /mcp"]
```

## Contributing and governance

| Doc | Covers |
| --- | --- |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Branching, `git commit -s` DCO sign-off, sources, and review |
| [SUPPORT.md](SUPPORT.md) | Where to send questions, ideas, corrections, and bugs |
| [SECURITY.md](SECURITY.md) | Private vulnerability reporting and repository posture |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | Contributor Covenant 3.0 |
| [AGENTS.md](AGENTS.md) | Repository rules for coding agents |

## License

Everything Colorado Startups wrote in this repository is dedicated to the public domain under [CC0-1.0](LICENSE). `CODE_OF_CONDUCT.md` is adapted from Contributor Covenant 3.0 under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
