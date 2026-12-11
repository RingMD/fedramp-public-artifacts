# RingMD Telemedicine: Vulnerability Detection and Response Activity Report (SAMPLE)

> **Sample with fictional examples.** Every vulnerability in this report is a fictional example, written to
> show the layout of the monthly report RingMD issues under VER-TFR-MHR. No entry describes a real
> vulnerability in the RingMD Telemedicine offering.

| | |
|---|---|
| Provider / offering | RingMD USA Inc. / RingMD Telemedicine (FedRAMP ID FR2209555576, Rev5 Class C) |
| Reporting period | 2026-11-01 to 2026-11-30 (all activity since the previous report) |
| Generated | 2026-12-01 |
| Machine-readable copy | `sample-activity-report.json` (FedRAMP historical activity schema, 2026-06-24) |
| Prepared by | RingMD DevSecOps |

## 1. Overview of activity in the period

- **Scanning.** Authenticated host scanning by agent, web application, database and container image scans; static analysis and dependency auditing on every code change.
- **Advisories.** Vendor advisories and the CISA Known Exploited Vulnerabilities catalog were reviewed; 5 catalogued vulnerabilities were open or closed in the period.
- **Public reports.** One report was received through the public vulnerability reporting mailbox.
- **Assessment.** One finding came from the annual independent assessment.
- **Verification and validation.** The monthly machine verification and the quarterly non-machine verification were completed; process failures they found are listed below as vulnerabilities.
- **Incidents.** Two internet-reachable, likely exploitable vulnerabilities were rated N4 at evaluation and handled as reportable incidents until they were reduced to N3.

## 2. Summary

| Type | Vulnerabilities or groups |
|---|---|
| Accepted | 5 |
| Internet-Reachable | 5 |
| Non-Internet-Reachable | 20 |
| Likely Exploitable | 8 |
| Non-Likely Exploitable | 17 |
| Known Exploited | 5 |
| Partially Mitigated | 8 |
| Fully Mitigated | 5 |
| Remediated | 5 |
| **Total in this report** | **25** |

One vulnerability can be counted under several types. Overdue vulnerabilities: 0.

## 3. Vulnerabilities that are not accepted (VER-RPT-VDT)

IRV = internet-reachable. LEV = likely exploitable. N = Potential Agency Impact rating now. Times are UTC dates.

| ID | Description | Detected (source) | Evaluated | IRV | LEV | N | Reductions completed | Next reduction | Overdue | Disposition | Information for agencies |
|---|---|---|---|---|---|---|---|---|---|---|---|
| RMD-EX-0006 | Privilege escalation in a container runtime component on the application host group (grouped). | 2026-11-03 (Authenticated host scan) | 2026-11-04 | No | Yes | N2 | N2 on 2026-11-09 | N0 by 2026-12-10 | No | Open | Could disrupt sessions for one agency until mitigated. Rated N3 at evaluation. Status: partially mitigated. Workload permissions were restricted; the patched runtime is in staging. |
| RMD-EX-0007 | Deserialization weakness in an internal queue consumer. | 2026-11-05 (Static analysis in the build pipeline) | 2026-11-07 | No | Yes | N2 | N2 on 2026-11-12 | N0 by 2026-12-15 | No | Open | Could disrupt sessions for one agency until mitigated. Rated N3 at evaluation. Status: partially mitigated. Input validation was added at the producer; the library upgrade is scheduled. |
| RMD-EX-0008 | Over-broad role permission on an internal automation identity. | 2026-11-10 (Monthly machine verification and validation) | 2026-11-11 | No | Yes | N3 | N3 on 2026-11-13 | N1 by 2026-12-05 | No | Open | Could expose or interrupt service for one agency, or disrupt more than one. Rated N4 at evaluation. Status: partially mitigated. The unused permissions were removed; the role is being split. |
| RMD-EX-0009 | Request-handling flaw in a web framework component behind the load balancer. | 2026-11-24 (Web application scan) | 2026-11-25 | Yes | Yes | N3 | None yet | N2 by 2026-12-08 | No | Open | Could disrupt sessions for one agency until mitigated. Status: evaluated, mitigation in progress. A filtering rule is being tested in staging. |
| RMD-EX-0010 | Injection weakness in a search parameter of an administrative report. | 2026-11-26 (Public vulnerability report mailbox) | 2026-11-28 | Yes | Yes | N3 | None yet | N1 by 2026-12-09 | No | Open | Could disrupt sessions for one agency until mitigated. Status: evaluated, mitigation in progress. The report is limited to authenticated administrators. |
| RMD-EX-0011 | Kernel flaw on the database host group (grouped). Known Exploited Vulnerability (fictional catalog entry, due 2026-12-18). | 2026-11-04 (CISA KEV catalog review) | 2026-11-05 | No | No | N2 | N2 on 2026-11-08 | N0 by 2026-12-12 | No | Open | Narrow effect on agency users of one feature; no federal customer data exposed. Rated N3 at evaluation. Status: partially mitigated. The affected module is unloaded; the kernel update is scheduled before the catalog due date. |
| RMD-EX-0012 | Flaw in a compression library in a base container image. Known Exploited Vulnerability (fictional catalog entry, due 2026-12-20). | 2026-11-12 (Container image scan in the registry) | 2026-11-13 | No | No | N1 | N1 on 2026-11-15 | N0 by 2026-12-11 | No | Open | Minimal effect; no path to federal customer data. Rated N2 at evaluation. Status: partially mitigated. The affected code path is not called; images are being rebuilt on the updated base. |
| RMD-EX-0013 | Remote flaw in a TLS-terminating component. Known Exploited Vulnerability (fictional catalog entry, due 2026-12-04). | 2026-11-06 (CISA KEV catalog review) | 2026-11-06 | Yes | Yes | N2 | N3 on 2026-11-07; N2 on 2026-11-18 | N0 by 2026-12-03 | No | Open | Could expose or interrupt service for one agency, or disrupt more than one. Rated N4 at evaluation. Status: partially mitigated. Handled as a reportable incident until reduced to N3 on 2026-11-07; reduced to N2 on 2026-11-18 by an edge filtering rule. |
| RMD-EX-0014 | Authentication bypass in a third-party media component. Known Exploited Vulnerability (fictional catalog entry, due 2026-12-11). | 2026-11-13 (Vendor security advisory) | 2026-11-13 | Yes | Yes | N2 | N3 on 2026-11-15; N2 on 2026-11-20 | N0 by 2026-12-09 | No | Open | Could expose or interrupt service for one agency, or disrupt more than one. Rated N4 at evaluation. Status: partially mitigated. Handled as a reportable incident until reduced to N3 on 2026-11-15. |
| RMD-EX-0015 | File upload handling flaw in an image conversion library. Known Exploited Vulnerability (fictional catalog entry, due 2026-12-15). | 2026-11-17 (Dependency audit in the build pipeline) | 2026-11-18 | Yes | Yes | N2 | N2 on 2026-11-21 | N0 by 2026-12-10 | No | Open | Could disrupt sessions for one agency until mitigated. Rated N3 at evaluation. Status: partially mitigated. Uploads of the affected format are rejected at the edge. |
| RMD-EX-0016 | Unused network service enabled on a utility host. | 2026-11-02 (Monthly least-functionality review) | 2026-11-03 | No | No | N1 | N1 on 2026-11-04 | None planned | No | Fully Mitigated | Minimal effect; no path to federal customer data. Rated N2 at evaluation. Service disabled and blocked by security group; removal from the image is scheduled. |
| RMD-EX-0017 | Outdated logging library in an internal service. | 2026-11-05 (Dependency audit in the build pipeline) | 2026-11-07 | No | No | N1 | N1 on 2026-11-10 | None planned | No | Fully Mitigated | Minimal effect; no path to federal customer data. Rated N2 at evaluation. Vulnerable feature disabled by configuration. |
| RMD-EX-0018 | Scanner signature update ran late for one scan window (process failure treated as a vulnerability). | 2026-11-09 (Monthly machine verification and validation) | 2026-11-09 | No | No | N1 | N1 on 2026-11-10 | None planned | No | Fully Mitigated | Minimal effect; no path to federal customer data. Rated N2 at evaluation. Scan re-run with current signatures; an alert on update age was added. |
| RMD-EX-0019 | Configuration drift on one application host against the hardened baseline. | 2026-11-16 (Integrity monitoring) | 2026-11-17 | No | No | N1 | N1 on 2026-11-17 | None planned | No | Fully Mitigated | Minimal effect; no path to federal customer data. Rated N2 at evaluation. Setting restored from code; the host is scheduled for replacement. |
| RMD-EX-0020 | Stale statement in an access procedure that no longer matched the approval workflow. | 2026-11-18 (Quarterly non-machine verification and validation) | 2026-11-20 | No | No | N1 | N1 on 2026-11-24 | None planned | No | Fully Mitigated | Minimal effect; no path to federal customer data. Rated N2 at evaluation. Interim instruction issued; the procedure revision is in review. |
| RMD-EX-0021 | Operating system package update on the application host group (grouped). | 2026-11-01 (Authenticated host scan) | 2026-11-02 | No | No | N0 | N0 on 2026-11-06 | None planned | No | Remediated | Narrow effect on agency users of one feature; no federal customer data exposed. Rated N2 at evaluation. Patched through change management and verified by re-scan. |
| RMD-EX-0022 | Vulnerable transitive dependency in the web application. | 2026-11-03 (Dependency audit in the build pipeline) | 2026-11-04 | No | No | N0 | N0 on 2026-11-05 | None planned | No | Remediated | Minimal effect; no path to federal customer data. Rated N2 at evaluation. Dependency upgraded; verified in the build pipeline. |
| RMD-EX-0023 | Database engine minor version behind the supported patch level. | 2026-11-08 (Database scan) | 2026-11-10 | No | No | N0 | N0 on 2026-11-19 | None planned | No | Remediated | Narrow effect on agency users of one feature; no federal customer data exposed. Rated N2 at evaluation. Upgraded in a maintenance window and verified by re-scan. |
| RMD-EX-0024 | Base image flaw in an internal worker image. | 2026-11-11 (Container image scan in the registry) | 2026-11-12 | No | No | N0 | N0 on 2026-11-14 | None planned | No | Remediated | Minimal effect; no path to federal customer data. Rated N2 at evaluation. Image rebuilt and redeployed; the old image was removed from the registry. |
| RMD-EX-0025 | Missing security header on an internal administration page. | 2026-11-14 (Annual independent assessment) | 2026-11-17 | No | No | N0 | N0 on 2026-11-22 | None planned | No | Remediated | Minimal effect; no path to federal customer data. Rated N2 at evaluation. Header added and verified by the web application scan. |

## 4. Accepted vulnerabilities (VER-RPT-AVI)

A vulnerability that is not, or will not be, fully mitigated or remediated within 192 days of evaluation.

| ID | Description | Detected (source) | Evaluated | IRV | LEV | N | Why it is accepted | Information for agencies |
|---|---|---|---|---|---|---|---|---|
| RMD-EX-0001 | Denial-of-service weakness in a parsing library bundled with an internal reporting worker. | 2026-03-02 (Authenticated host scan) | 2026-03-04 | No | No | N1 | No fixed upstream release exists. Not reachable from the internet and the affected function is disabled; accepted by the VP of Engineering and re-evaluated every reporting period. | Status: accepted. Agencies need take no action. Will be remediated when the supplier publishes a fix. |
| RMD-EX-0002 | Outdated cryptographic helper in a dependency used only by an internal batch job. | 2026-03-18 (Dependency audit in the build pipeline) | 2026-03-21 | No | No | N2 | The fix requires a major framework upgrade scheduled beyond 192 days from evaluation. | Status: accepted. The job processes no federal customer data in transit. Upgrade planned for 2027 Q2. |
| RMD-EX-0003 | Local information disclosure in an operating system utility on a legacy worker host group (4 hosts, grouped). | 2026-04-06 (Authenticated host scan) | 2026-04-07 | No | No | N1 | Operating system vendor has marked the package as will-not-fix for this release; the host role is being retired. | Status: accepted. Requires local shell access, which is limited to brokered administrator sessions. |
| RMD-EX-0004 | Weaker protocol option enabled on one internal service-to-service connection. | 2026-04-20 (Monthly configuration review) | 2026-04-24 | No | No | N2 | Documented operational requirement: the supplier integration needs the older protocol option until the supplier completes its own upgrade. | Status: accepted. The connection stays inside the private network and is restricted by security group to two endpoints. |
| RMD-EX-0005 | Quarterly review of one supplier attestation was recorded late (process failure treated as a vulnerability). | 2026-04-28 (Quarterly non-machine verification and validation) | 2026-04-30 | No | No | N1 | Process weakness that needs a tooling change planned for a later quarter. | Status: accepted. A calendar-driven reminder is in place; automated tracking is planned. |

## 5. Responsible disclosure

This report leaves out exploit instructions, host names, addresses and sensitive configuration detail (VER-RPT-NID). Necessary parties who need more detail to make a risk decision can ask the RingMD security contact.
