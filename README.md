# ocean-data-repo

Real-time ocean data, fetched on a schedule and published as static JSON for
[oceansensing.org](https://oceansensing.org) to draw.

**This repository is frozen. It stopped publishing on 2026-08-16.**
[`realtime-data-repo`](https://github.com/oceansensing/realtime-data-repo)
publishes the same contract in its place. GitHub Pages goes on serving the
last published tree, so the data under it is a snapshot of 2026-08-16 and
ages from here. **Anything reading it is reading a fossil.**

**This is not a public service.** The repository is public because GitHub
Pages requires it, not as an offer. There is no stability guarantee, no
versioning, no notice before a file changes shape or disappears, and no
support. If you need this data, go to the sources below — they publish it
properly and they are who deserve the credit and the traffic.

## Sources

| data | source |
| --- | --- |
| storms | NOAA National Hurricane Center |
| saildrones | NOAA PMEL |
| gliders | IOOS, NOC/BODC, OTN, VOTO |
| Argo floats | Argo GDAC via Ifremer |
| currents, SST, salinity | US Navy ESPC-D-V02, via HYCOM |
| observed SST | NOAA PSL OISST v2.1 |
| 10 m wind | ECMWF IFS open data (CC BY 4.0) |

The static data committed in `map/` is the GEBCO isobaths and the Natural
Earth coastline and borders.

**License:** the workflow and documentation are copyright (c) 2026 Donglai
Gong, all rights reserved — see [LICENSE.md](LICENSE.md). The
scientific data belongs to its sources, as above.
