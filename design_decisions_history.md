# Design decisions history

## Continuation documentation implementation reference — 2026-12-11 18:17 CET

Implementation commit: `4f684e16de3c3b2f20929c0b93333ae74e705911`. It updates the README and existing
continuation/decision documentation only; release metadata and executable content
are unchanged. New relative links, documentation-only diff scope, whitespace and
added-content privacy checks passed. Historical failures and verification limits
remain explicit. No deployment, formal review or recreation test was performed.

Publication is completed only when SSH push and independent remote-main readback
match the final documentation commit; the local implementation commit alone is
not evidence of publication.

## Repository continuation and review boundaries — 2026-12-11 18:15 CET

User decision (2026-12-11 CET, exact decision time not independently retained):
preserve necessary project understanding and missing decisions in owning Git
repositories, with sensitive operational context in the existing private
companion. No chat backup or new shared Dolt service is the recovery baseline;
Beads remains the live tracker. This entry implements documentation recovery,
not a runtime/architecture change or transferred operational permission.

Earlier decisions and outcomes remain authoritative:

- The workshop supplies its Satellite and clients; setup runs separately on each
  participant's AAP, without a central store of participants' AAP credentials.
  This supersedes the older proposed private RHEL7 CaC apply route. The existing
  public setup and the private companion's December 7 supersession entry agree.
- The user confirmed the separate inventory on December 8 (entry below).
  Keep Workshop Inventory unchanged and retain the workshop-compatible runtime.
- Four cycles and idempotent reruns passed on December 7; further workshops,
  later cycles and the full CVE-input path are not established by that evidence.
- The user deferred the general after-rewrite review on December 7 (13:27 and
  21:18 CET statements in the shared rewrite conversation). Include RHEL7 where
  it copied the reviewed RHEL9 code. Concrete findings stay in the RHEL9 TODO;
  successful functional tests do not establish formal acceptance.

README now provides the continuation entry point and protected-context ownership.
No code/version, workshop object, credential or local access file changed.
Fresh-agent recreation and current workshop availability were not tested.
Documentation implementation commit will be recorded in the following entry.

## 2026-12-08 04:48 CET — Own inventory confirmed by the user (WF5, decision)

- Decided: the user confirmed the earlier agent choice "own inventory 'RHEL sniper
  patching rhel7' instead of the 'Workshop Inventory'" (entry "Repository created from
  the rhel7 track"), on the condition that it is the same architecture as rhel9.
- Checked before recording: rhel9 uses the same pattern — its own inventory "RHEL
  sniper patching rhel9" (private CaC), groups `sniper_test` and `sniper_prod`, demo
  configuration as inventory variables. rhel7 differs only in being created by
  `setup.yml` instead of the CaC apply.
- Why: the playbooks keep rhel9's group addressing (`setup.yml` lines 152-180, about
  30 lines) and the shared workshop inventory stays unchanged.
- Alternatives rejected: add groups and variables to the Workshop Inventory (changes
  a shared workshop object); use the Workshop Inventory unchanged (playbooks and
  variable handling would diverge from rhel9).
- No code change; this supersedes the "Agent choice" label of that item.

## 2026-12-07 CET — First workshop test passed (WF5)

Workshop AAP (controller 4.5.30), code `a335bd2`. Objects created through the API as a
participant would: Project 91 — "RHEL sniper patching rhel7", Job template 92 — "RHEL
sniper patching rhel7 - Setup" (Inventory 2 — "Workshop Inventory", Credential 6 —
"Controller Credential", execution environment 4 — "auto_satellite workshop execution
environment").
- Setup: Job 45 created Inventory 5 — "RHEL sniper patching rhel7" and Job templates
  93-98 (19:06 CET, 32 s); Job 47 rerun changed=0; Job 53 after the host fix; Job 121 final rerun changed=0.
- Prepare demo: Job 55, 19:09-19:16 CET (6 min 20 s), cutoff 2023-11-07 (day before
  RHSA-2023:6823), 14 outstanding security advisories listed; Job 59 rerun changed=0.
- Cycle 1, RHSA-2023:6823 / cutoff 2023-11-10: Jobs 60, 61, 62, 64, 65, 66, 67, 68,
  70, 71, 72, 73; 19:17-19:39 CET (21 min 39 s). Targeted patch 69 s / 66 s, 7.0 MB;
  first patch rebooted (a reboot was already pending on node1).
- Cycle 2, RHSA-2023:6885 / cutoff 2023-11-17: Jobs 74, 76, 77, 79, 80, 81, 82, 83,
  85, 86, 87, 88; 19:39-20:03 CET (23 min 17 s). Targeted 71 s / 66 s, 5.7 MB; full
  1 min 54 s / 1 min 50 s, 6.8 MB.
- Cycle 3, RHSA-2023:7423 (kernel) / cutoff 2023-11-24: Jobs 90, 91, 93, 94, 95, 96,
  98, 99, 101, 102, 103, 104; 20:03-20:29 CET (25 min 46 s). Targeted 2 min 9 s /
  2 min 4 s, 76 MB, both rebooted; full 68 s / 64 s, 5.7 MB.
- Cycle 4, RHSA-2023:7513 (linux-firmware) / cutoff 2023-12-04: Jobs 105, 107, 108,
  110, 111, 112, 113, 115, 117, 118, 119, 120; 20:29-20:53 CET (24 min 15 s).
  Targeted 2 min 12 s / 2 min 8 s, 80 MB, both rebooted; full update had nothing to install.
All jobs successful; every "Check patch" reported the IDs fixed (or no advisory
outstanding after the full update) and no reboot pending. Minor update about 4 min,
cutoff update 6.5-7 min, promote about 9 s, each yum run about 1 min of metadata
refresh plus at most 2 s download. Not tested: other workshop instances (names
assumed identical), cycles after the ones listed, CVE input in the demo jobs (the
`--cve` yum filter was checked by hand on node1 before the test).

## 2026-12-07 CET — Fixes during the first workshop test (WF5, implemented)

- 19:07 CET, Job 49 — "RHEL sniper patching rhel7 - Prepare demo" failed: the job's
  inventory had no hosts (`groups.sniper_test` empty). Cause: `ansible.controller`
  4.4.8 `host` sends `enabled: null` when the option is unset, AAP 2.4 stored both
  clients as disabled. Fix `f6859d0`: `enabled: true` in `setup.yml`. Result: Job 53
  — "RHEL sniper patching rhel7 - Setup" enabled both hosts (19:09 CET).
  - Side finding, 19:08 CET: Job 50 (Setup, launched right after the push) still ran
    the previous commit, because the project syncs on launch only after its 300 s
    cache (rhel9's setting). Not a defect for participants (they do not push); after a
    repository update wait 5 minutes or sync the project (README).
- 19:16 CET, Job 56 — "Prepare demo" (idempotency rerun) failed: the report task's
  loop is templated although its block is skipped, and the skipped errata read has no
  `host_errata`. Fix `a335bd2`: `map(attribute='host_errata', default=[])`. Result:
  Job 59 — "Prepare demo" succeeded, changed=0 (19:17 CET).

## 2026-12-07 CET — Repository created from the rhel7 track, derived from rhel9 (WF5, implemented)

Created from the rhel7 track of the WF5 lean rewrite. The demo playbooks are copies
of the lean rhel9 demo playbooks in `kvegh/RHEL-sniperpatching-rhel9` at commit
`394de33` (`playbooks/demo-*.yml`, `playbooks/vars/requested-ids.yml`), changed only
where the workshop requires it. The earlier rhel7 code (`playbooks/old/` in the rhel9
repository, worked in a workshop on 2026-11-05) served only as behaviour reference.
Version 0.0.1 (new project).

Applicable user decisions (recorded in the rhel9 repository's history, 2026-12-06/07):
- "rhel7: one self-configuring setup playbook per workshop AAP": `playbooks/setup.yml`
  runs as a job template in each workshop AAP and configures that AAP with
  `ansible.controller`; values fixed in the playbook, no secrets or workshop addresses
  in this public repository; generic object definitions here approved by the user.
- "Scope of the rhel7 version" / "rhel7 scope confirmed from the working code": no
  infrastructure, no Satellite installation, no manifest; demo preparation on the
  provided Satellite (own lifecycle path and content view on the workshop's
  repositories, live cutoff, clients moved) plus the demo jobs.
- "Content view setup per version": live cutoff derivation from the two hosts'
  outstanding errata in plain Jinja; collection 3.14 filter handling.
- "Host identity checks dropped in both versions".
- "Two public repositories per runtime": this repository holds the Core 2.15 /
  `redhat.satellite` 3.14 runtime; no `collections/requirements.yml`.
- "Download policy on_demand ... measure every patch run": patch duration and yum's
  download summary in the job output.
- User directions 2026-12-07 (via the coordinator): base the code on the rhel9 code,
  keep it identical except for strictly necessary adjustments in four categories
  (workshop environment, old AAP/Core 2.15, Satellite collection 3.14, RHEL 7); rhel7
  runs entirely on the workshop's own AAP, not on the AutoDeploy AAPs.

Differences to rhel9 `394de33`, with category:
- Workshop environment: no Satellite CA task (`tasks/satellite-ca.yml` not copied):
  the workshop Satellite has a publicly trusted certificate; `module_defaults` set
  `validate_certs: true` instead of `ca_path`, because the workshop's Satellite
  credential injects `SATELLITE_VALIDATE_CERTS=false`; the `uri` task drops `ca_path`.
- Workshop environment: "Prepare demo" derives the cutoff live (day before the
  earliest outstanding security advisory of the two clients, read with
  `host_errata_info` before the move) instead of the fixed GA cutoff; cutoff, filters
  and version 1.0 only while version 1.0 does not exist; reports the advisories.
- Workshop environment: "Prepare demo" moves the registered workshop clients into
  Test/Prod (`redhat.satellite.host`) instead of creating activation keys (rhel9
  registers its own clients); the repository list therefore carries only name and
  product, the content view task passes it unmapped.
- Workshop environment: no CVE catalog; "Check patch" without IDs requires that no
  advisory at all is outstanding (the check after the full update) instead of
  checking the catalog CVEs; the catalog display task is dropped.
- Workshop environment: example IDs in the "Create minor update" message are RHEL 7
  advisories.
- Satellite collection 3.14: the original-packages filter needs `rule_state: absent`
  (3.14 would otherwise add an rpm rule named after the filter); the erratum date
  rule is managed inline by `content_view_filter` in "Prepare demo" (a separate
  `content_view_filter_rule` task would fight over `date_type` with the filter
  module's defaults). "Publish cutoff update" keeps rhel9's `content_view_filter_rule`.
- Satellite collection 3.14: comment "gap in 3.14.0" for the incremental update.
- RHEL 7: `yum update-minimal`/`yum update` instead of `dnf upgrade-minimal`/
  `dnf upgrade`; `needs-restarting -r` (yum-utils) instead of
  `dnf needs-restarting --reboothint`; `yum updateinfo list installed <filter>` and
  `yum updateinfo list <filter>` (outstanding) instead of `dnf updateinfo list
  --installed/--available`; variable `sniper_yum_filters`; the nothing-to-do marker
  is yum's "No packages marked for update".
- Old AAP (2.4): `setup.yml` with `ansible.controller` 4.4.8 creates the project,
  inventory, groups, label and job templates in the workshop AAP (rhel9 gets them from
  the private CaC through the AutoDeploy deployer). Hosts get `enabled: true`
  explicitly (fix below).

Agent choices (not user decisions):
- Agent choice: own inventory "RHEL sniper patching rhel7" (node1 in `sniper_test`,
  node2 in `sniper_prod`, demo configuration as inventory variables) instead of the
  "Workshop Inventory", so the playbooks keep rhel9's host groups and the workshop
  inventory stays unchanged. The workshop machine and Satellite credentials are reused.
- Agent choice: the Setup job template uses the workshop's "Controller Credential"
  (present in the workshop, injects the AAP login); a participant creates the project
  and the Setup job template by hand (README).
- Agent choice: one execution environment for all job templates, "auto_satellite
  workshop execution environment" (checked from the image
  `quay.io/acme_corp/auto_satellite_ee:latest`, digest `sha256:73606d0f...`: Core
  2.15.11, Python 3.9.19, `redhat.satellite` 3.14.0, `ansible.controller` 4.4.8). The
  default EE was not checked (not needed).
- Agent choice: Test client node1, Prod client node2 (identical patch level, 26
  outstanding errata each, 14 security).
- Agent choice: names `sniper-rhel7` (content view), `sniper-rhel7-Test`,
  `sniper-rhel7-Prod` (lifecycle), filters `original-packages`, `errata-cutoff`, label
  `sniper_rhel7`; prefixed so they cannot collide with workshop objects.
- Agent choice: no demo workflow (the demo is presented step by step).
- Agent choice: reboot timeout 900 s (as the earlier rhel7 code).

Review of the stopped earlier agent's uncommitted `playbooks/`: it was written from
scratch on the old code; replaced by the rhel9 copies per the user direction. Reused
from it: the live cutoff Jinja (noon-of-the-previous-day date arithmetic), the host
move and the yum check without IDs.

Commits: `159d1a3` (code), fixes below, documentation in the following commits.
