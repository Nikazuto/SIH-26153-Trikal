# Sample capture files for the NETFORECAST console

Five CIC-IDS2017 `TrafficLabelling` CSVs (85 columns, identical header to the
real `*_pcap_ISCX.csv` exports). Upload any of them in the console's
**Ingest CSV** tab. Each one refits the P5 risk model on its own contents, so
every file produces a different result — different centroids, different
flagged windows, different ATT&CK tactics, different metrics.

| file | windows | character | what it demonstrates |
|---|---|---|---|
| `sample-A-PortScan-Afternoon` | 25 | sustained port sweep | rule 1 fires → **Reconnaissance** |
| `sample-B-DDos-Afternoon` | 23 | volumetric SYN flood | high P, but **Unclassified** — the 2-rule table declines to guess |
| `sample-C-Infiltration-Beacon` | 29 | recon → periodic C2 beacon | low-and-slow; few windows cross threshold |
| `sample-D-Benign-Baseline` | 24 | clean traffic only | `fit_risk_model` raises **ModelError** (no attack centroid) — the honest failure path |
| `sample-E-Patator-BruteForce` | 23 | FTP/SSH Patator | mixed Reconnaissance / Unclassified |

The real full-size `Friday-*_pcap_ISCX.csv` files work too — a 98 MB / 286k-row
capture streams through in about three seconds.
