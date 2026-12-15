# How the lab's AI-assisted security audit was run

*From the audit's brief and the method and counts of its findings, 2026-10-19. Individual findings are not published:
they describe weaknesses that may still be open.*

## The ask

On 2026-10-19 I asked for an audit of the whole home network and its mesh VPN against published security practice and
known vulnerabilities, to tighten it without breaking everyday use. An AI agent session in the Claude Science app wrote
the brief, and a session dedicated to the audit ran it. Scope: every device in the lab's device table, the mesh VPN's
own settings, and the services each device exposes.

The brief's rules:

- Phase 1 is read-only everywhere: no change until I have reviewed the findings and approved each fix.
- A protected list of everyday functions (cameras, printing, backups, remote access, and others); every fix names what
  it could break and how to undo it.
- Secrets are reported by existence, permissions and non-secret fields only.
- Issues already on record are verified, not rediscovered.

## The method

1. **Inventory**, measured rather than inferred: what listens on each host and whether it is reachable from the LAN,
   the mesh VPN or the internet, from a network scan, each host's socket list, and the VPN's policy and node list.
   The brief called for read-only sub-agents, one host each in parallel, and a single agent for the firewall, which
   is slow and sits on the path to everything else.
2. **Standards**, cited by name and section: the mesh VPN vendor's security best practices, the firewall's and
   Proxmox's own documentation, CIS Benchmarks, NIST SP 800-53 and SP 800-207.
3. **Vulnerabilities**: installed versions checked against NVD, vendor advisories and distribution trackers.
4. **Ranking**, desk work only: score = exposure × impact. Exposure: internet 4, mesh-wide 3, LAN-wide 2, local or
   physical 1, none 0. Impact: root on the hypervisor or firewall 5; a credential, camera or data read 4; lateral
   movement 3; denial of service 2; hygiene 1. Adjustments include +2 for a CISA KEV or CVSS 9+ item with a fix
   available, and −1 for a row that rests on an unmeasured fact.
5. **Each row** gives its evidence (the command and its result), the standard and section it fails, the fix (the
   vendor's documented setting, or "no upstream fix, proposal"), what the fix could break, and how to undo it.
6. **Fixes** go one at a time, each approved by me and logged in that device's change log.

## Result

- 141 standards findings and 1,289 CVE rows merged into a 50-row ranked table. A control that fails on several hosts
  is one row naming them; CVEs collapse into one patch-posture row per host.
- 24 of the 50 rows are provisional, because each rests on a fact not yet measured.
- 114 of the 141 standards findings had their section text confirmed; 11 had no authoritative source and are labelled
  common practice.
- A proposed fix order for the first 15 rows, grouped by maintenance window.

Phase 1 was meant to change nothing, and two slips are on record: one mis-redirected read created an empty file, and
the ranking step wrote four scratch files in error. Both were logged, not hidden.

## Lessons

- Rank by exposure and impact together; a severe CVE behind three layers can matter less than a mild one on the
  internet.
- Mark what was not measured. A provisional row says so, and so does a citation whose section text was not read.
- The audit stated its own limits on coverage and sources, and every row carries them. Which fixes have been applied
  since is outside this page.
