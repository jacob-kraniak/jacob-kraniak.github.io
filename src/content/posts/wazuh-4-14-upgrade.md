---
title: "Build log — Wazuh 4.8.2 to 4.14.11, and getting the hypervisor agent back"
description: "Two weeks of lab notes: the SIEM manager finally moved off 4.8.2, the hypervisor's agent came back, and the Omada rules are merged but still blocked on a duplicate rule ID."
pubDate: 2026-11-29
project: datacenter-build
tags: [wazuh, proxmox, omada, build-log]
draft: false
---
<!-- draft: review before publish -->

Build log for 16–29 November.

## The Wazuh upgrade

The Wazuh stack on CT 100 was still on 4.8.2, tracked in [#44](https://github.com/jacob-kraniak/home-network-security/issues/44). On 26 November the indexer, manager, and dashboard moved to **4.14.11-1**. Filebeat is on 7.10.2.

The steps, in order:

- Ran a `vzdump` of the container on Proxmox first.
- Added the three malicious-IOC CDB lists that 4.12 and later expect in `ossec.conf`.
- Pointed the dashboard config at the renamed certificate files and the local indexer.
- Rotated the dashboard admin and service account passwords with `wazuh-passwords-tool.sh`. The values are not in the repo.
- Disabled the Wazuh apt repository again after the upgrade.

The dashboard is back up. [#44](https://github.com/jacob-kraniak/home-network-security/issues/44) is closed.

## The hypervisor agent

The Proxmox host's agent had been disconnected since mid-October, waiting on this upgrade ([#57](https://github.com/jacob-kraniak/home-network-security/issues/57)). The new manager did not fix it on its own. The host needed two edits:

- I commented out a leftover `cdrom://` line in apt `sources.list`.
- The agent `ossec.conf` had a `<vulnerability-detection>` block in the wrong place and a malformed `<github>` block. I removed both.

After that, the agent upgraded to 4.14.11 and came back as Active. The Portainer container's agent and two workstation agents also show Active. I only recorded a package version for the hypervisor agent. One stale duplicate agent is still registered. Removing it is a manual decision, so [#57](https://github.com/jacob-kraniak/home-network-security/issues/57) stays open.

## What is still not done

Merged is still not installed. The Omada real-time rules from [PR #59](https://github.com/jacob-kraniak/home-network-security/pull/59) are in git, not on the manager. While checking the new manager, `wazuh-analysisd -t` failed: rule ID 100600 is defined in both `local_rules.xml` and `omada_controller_rules.xml`. That duplicate has to go before the rollout checklist in [#64](https://github.com/jacob-kraniak/home-network-security/issues/64) can run.

Earlier in those two weeks the Omada work was documentation only: an alert and event dictionary ([#59](https://github.com/jacob-kraniak/home-network-security/pull/59)), an incident type dictionary ([#60](https://github.com/jacob-kraniak/home-network-security/pull/60)), and a gap analysis with troubleshooting playbooks ([#62](https://github.com/jacob-kraniak/home-network-security/pull/62)). Two roadmap reconciles ([#61](https://github.com/jacob-kraniak/home-network-security/pull/61), [#63](https://github.com/jacob-kraniak/home-network-security/pull/63)) kept `ROADMAP.md` in line with that work.

Phase 2 is still open. The Cloud-to-local NetBox reconcile, a written restore path, and the close checkpoint are all still unchecked. A backup taken before an upgrade is not the same as a written restore path.

This is a home lab, not a finished SOC. AI tools helped draft the repo notes, and I reviewed and approved every change.

## Sources

- [PR #65](https://github.com/jacob-kraniak/home-network-security/pull/65): records the 4.14.11 upgrade and agent recovery. Merged 2026-11-26. Closes [#44](https://github.com/jacob-kraniak/home-network-security/issues/44).
- [wazuh-4.14-upgrade-2026-11-26.md](https://github.com/jacob-kraniak/home-network-security/blob/main/docs/services/wazuh-4.14-upgrade-2026-11-26.md)
- [#44](https://github.com/jacob-kraniak/home-network-security/issues/44): manager upgrade (closed) · [#57](https://github.com/jacob-kraniak/home-network-security/issues/57): disconnected and stale agents (open) · [#64](https://github.com/jacob-kraniak/home-network-security/issues/64): Omada real-time rollout checklist (open)
- [PR #59](https://github.com/jacob-kraniak/home-network-security/pull/59), [#60](https://github.com/jacob-kraniak/home-network-security/pull/60), [#61](https://github.com/jacob-kraniak/home-network-security/pull/61), [#62](https://github.com/jacob-kraniak/home-network-security/pull/62), [#63](https://github.com/jacob-kraniak/home-network-security/pull/63)
- [ROADMAP.md](https://github.com/jacob-kraniak/home-network-security/blob/main/docs/ROADMAP.md) · [phase-2-close-linkedin.md](https://github.com/jacob-kraniak/home-network-security/blob/main/docs/phases/phase-2-close-linkedin.md)
