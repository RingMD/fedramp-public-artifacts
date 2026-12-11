# RingMD Telemedicine: FedRAMP Certification Package Overview

| | |
|---|---|
| Provider | RingMD USA Inc. |
| Cloud service offering | RingMD Telemedicine |
| FedRAMP ID | FR2209555576 |
| Certification | FedRAMP Rev5, Class C (Moderate), agency path |

This repository is where RingMD publishes the public parts of its FedRAMP certification package and
its public security notices. It serves as the Certification Package Overview address in RingMD's
vulnerability reports until the full overview is in place.

## VDR/VER migration status

RingMD has migrated to the FedRAMP Vulnerability Detection and Response (VDR) and Vulnerability
Evaluation and Reporting (VER) rules. As of 2026-12-10, 36 of the 37 provider rules are fully
implemented and one (VDR-TFR-MVX) does not apply to Rev5 offerings. No corrective action plan is open.

| File | What it is |
|---|---|
| [`vdr-ver/mini-sdr.json`](vdr-ver/mini-sdr.json) | VDR/VER Migration Progress Report Mini-SDR (JSON) |
| [`vdr-ver/mini-sdr.csv`](vdr-ver/mini-sdr.csv) | The same Mini-SDR as CSV |
| [`vdr-ver/sample/sample-activity-report.json`](vdr-ver/sample/sample-activity-report.json) | Sample machine-readable activity report. Every entry is a fictional example. |
| [`vdr-ver/sample/sample-activity-report.md`](vdr-ver/sample/sample-activity-report.md) | Sample human-readable activity report. Every entry is a fictional example. |
| [`vdr-ver/sample/sample-activity-report.pdf`](vdr-ver/sample/sample-activity-report.pdf) | The same sample report as PDF |

## Vulnerability activity reports

RingMD produces a vulnerability activity report every month and delivers it to FedRAMP and to each
agency customer. Reports about real vulnerabilities are not published here. Agency customers can
request them, and further detail, from their RingMD account contact.
