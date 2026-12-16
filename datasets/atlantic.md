---
title: 'Satellite Network Connectivity during a Trans-Atlantic Flight'
desc: 'HiPerConTracer performance data and OSM Tracker GNSS tracking of a trans-Atlantic flight between New York - John F. Kennedy (JFK) and Oslo - Gardermoen (OSL)'
thumbnail: thumbnails/atlantic.png
publication: https://dx.doi.org/10.5281/zenodo.25281599
github: https://github.com/dreibh/hipercontracer
domain:
  - networks
modality:
  - text
tasks:
  - measurement
---

# Description

This repository contains a dataset with [HiPerConTracer](https://www.nntb.no/~dreibh/hipercontracer/) performance data and [OSM Tracker](https://github.com/labexp/osmtracker-android) GNSS tracking of a trans-Atlantic flight between New York - John F. Kennedy (JFK) and Oslo - Gardermoen (OSL).

Details:

 * Date: 2025-05-25 21:33 UTC - 2025-05-26 04:39 UTC
 * Flight: SK 924
 * Actual flight time: 7:06
 * Aircraft Type: Airbus A321-253NX(LR)
 * Aircraft Registration: SE-DMS
 * Seat: 1F
 * Meal Service Times:
     * Dinner:    from ca. 22:30 UTC
     * Breakfast: from ca. 03:20 UTC

# Paper

[Dreibholz, Thomas](https://www.nntb.no/~dreibh/); [Michelinakis, Foivos Ioannis](https://no.linkedin.com/in/foivosmichelinakis) and [Čičić, Tarik](https://www.simula.no/people/tarik): «[A Sleepless Night over the Atlantic Ocean – Analysing the Satellite Network Connectivity during a Trans-Atlantic Flight](https://web-backend.simula.no/sites/default/files/2026-01/M2EC2026.pdf)» ([PDF](https://web-backend.simula.no/sites/default/files/2026-01/M2EC2026.pdf), 9822&nbsp;KiB, 12&nbsp;pages, 🇬🇧), in *Proceedings of the 8th International Workshop on Recent Advances for Multi-Clouds and Mobile Edge Computing&nbsp;(M2EC) in conjunction with the 40th International Conference on Advanced Information Networking and Applications&nbsp;(AINA)*, Wellington/New Zealand, April&nbsp;2026,
\[[BibTeX](https://www.nntb.no/pub/nornet-publications/bibtex/M2EC2026-Atlantic.bib), [XML](https://www.nntb.no/pub/nornet-publications/bibxml/M2EC2026-Atlantic.xml)\].

# Dataset

[Dreibholz, Thomas](https://www.nntb.no/~dreibh/): «[Satellite Network Connectivity during a Trans-Atlantic Flight](https://ieee-dataport.org/documents/satellite-network-connectivity-during-trans-atlantic-flight)», DOI&nbsp;[10.5281/zenodo.25281599](https://dx.doi.org/10.5281/zenodo.25281599) (Zenodo) and DOI&nbsp;[10.21227/q0xf-t853](https://dx.doi.org/10.21227/q0xf-t853) (IEEE DataPort), January&nbsp;30, 2026.

# Data

## HiPerConTracer Results Files

[HiPerConTracer](https://www.nntb.no/~dreibh/hipercontracer/) Ping for ICMP and UDP:

 * Ping results as XZ-compressed [HiPerConTracer](https://www.nntb.no/~dreibh/hipercontracer/) files:

      * ICMP: data/Ping-ICMP-#88888888-0.0.0.0-*.hpct.xz
      * UDP: data/Ping-UDP-#88888888-0.0.0.0-*.hpct.xz

 * Ping results converted to a single, GZip-compressed CSV file:

      * ICMP: [data/Ping-ICMP.csv.gz](data/Ping-ICMP.csv.gz)
      * UDP: [data/Ping-UDP.csv.gz](data/Ping-UDP.csv.gz)

 * Traceroute results as XZ-compressed [HiPerConTracer](https://www.nntb.no/~dreibh/hipercontracer/) files:

      * ICMP: data/Traceroute-ICMP-#88888888-0.0.0.0-*.hpct.xz
      * UDP: data/Traceroute-UDP-#88888888-0.0.0.0-*.hpct.xz

 * Traceroute results converted to a single, GZip-compressed CSV file:

      * ICMP: [data/Traceroute-ICMP.csv.gz](data/Traceroute-ICMP.csv.gz)
      * UDP: [data/Traceroute-UDP.csv.gz](data/Traceroute-UDP.csv.gz)

 * [RFC 3550](https://www.rfc-editor.org/rfc/rfc3550.html) Jitter results as XZ-compressed [HiPerConTracer](https://www.nntb.no/~dreibh/hipercontracer/) files:

      * ICMP: data/Jitter-ICMP-#88888888-0.0.0.0-*.hpct.xz
      * UDP: data/Jitter-UDP-#88888888-0.0.0.0-*.hpct.xz

      Note: The HiPerConTracer results files include the raw Ping data (64 packets) of each Jitter measurement.

 * [RFC 3550](https://www.rfc-editor.org/rfc/rfc3550.html) Jitter results converted to a single, GZip-compressed CSV file:

      * ICMP: [data/Jitter-RFC3550-ICMP.csv.gz](data/Jitter-RFC3550-ICMP.csv.gz)
      * UDP: [data/Jitter-RFC3550-UDP.csv.gz](data/Jitter-RFC3550-UDP.csv.gz)

 * [Inter-Quartile Range (IQR)](https://en.wikipedia.org/wiki/Interquartile_range) Jitter results as XZ-compressed [HiPerConTracer](https://www.nntb.no/~dreibh/hipercontracer/) files:

      * ICMP: [data/Jitter-IQR-ICMP.hpct.xz](data/Jitter-IQR-ICMP.hpct.xz)
      * UDP: [data/Jitter-IQR-UDP.hpct.xz](data/Jitter-IQR-UDP.hpct.xz)

      Note: The IQR Jitter results have been computed from the raw Ping data of the RFC 3550 Jitter measurements.

 * [Inter-Quartile Range (IQR)](https://en.wikipedia.org/wiki/Interquartile_range) Jitter results converted to a single, GZip-compressed CSV file:

      * ICMP: [data/Jitter-IQR-ICMP.csv.gz](data/Jitter-IQR-ICMP.csv.gz)
      * UDP: [data/Jitter-IQR-UDP.csv.gz](data/Jitter-IQR-UDP.csv.gz)

The format of the results files is described on the [HiPerConTracer website](https://www.nntb.no/~dreibh/hipercontracer/), in [Results File Formats](https://www.nntb.no/~dreibh/hipercontracer/#results-file-formats).

## GNSS Tracking File

GNSS tracking recorded by OSM Tracker: [data/GNSS-Tracking.gpx](data/GNSS-Tracking.gpx)
