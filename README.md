# RHEL sniper patching (rhel7, workshop)

Version **0.0.1** (file [`VERSION`](VERSION)). Quick guide: [TLDR.md](TLDR.md).
Local RHEL 9 version and demo visualization: [kvegh/RHEL-sniperpatching-rhel9](https://github.com/kvegh/RHEL-sniperpatching-rhel9).

## Continuation status

Published application version remains **0.0.1**; this update changes documentation.
Read the setup/demo/test sections below and the
[decision history](design_decisions_history.md). The RHEL9 rewrite is the code's
origin, not a requirement to use its newer runtime: this project deliberately
retains the workshop's Core 2.15/Satellite collection 3.14 compatibility.

The public setup playbook configures each participant's AAP. A shared private
controller holding participants' credentials and a private RHEL7 CaC subtree were
earlier proposals superseded by this design. Existing protected workshop
credentials supply access; the private sniper companion retains necessary
protected operational context. Do not copy those inputs into this public repo.

Four complete cycles and unchanged setup/preparation reruns were verified in one
workshop on 2026-12-07. Other workshops, later cycles and the full CVE-input path
remain unverified. A listed procedure is not a statement that a workshop is
currently available. Confirm access, baseline and authorized scope before any
new run; resetting the content view cannot reverse installed packages.

The user deferred the general after-rewrite review on 2026-12-07. The applicable
copied-code findings are retained in the
[RHEL9 review findings](https://github.com/kvegh/RHEL-sniperpatching-rhel9/blob/main/TODO.md).
Functional success is not formal review acceptance. Preserve these limits and
existing holds; this knowledge review starts no workshop activity or cleanup.

Project continuation information belongs in owning Git documentation with
established protected inputs. Beads remains the live tracker. Neither full chat
restoration nor a shared Dolt service is a recovery prerequisite. Repository-only
fresh-agent recreation has not been verified by this documentation change.

## Purpose

Ansible Automation Platform (AAP) and Red Hat Satellite patch one security fix
("sniper" patch) instead of a full update: a CVE or advisory ID goes in, a minor
content view version with exactly the fixing advisories goes to Test, the Test
client is patched and checked, the tested version is promoted to Prod, Prod is
patched and checked. A later routine update moves the content view's erratum date
cutoff and updates everything up to that date.

This is the version for a provided Red Hat workshop (Satellite, AAP 2.4 and RHEL 7.9
clients). Everything runs on the workshop's own AAP: the setup playbook configures
that AAP, and all demo job templates live and run there. The code is the rhel9 demo
code with only the changes the workshop needs (see
[design_decisions_history.md](design_decisions_history.md)).

## Workshop prerequisites

A Red Hat Satellite/AAP workshop of the "automated Satellite" type provides, and this
version relies on:
- Satellite with the organization "Default Organization" and the synchronized
  repositories "Red Hat Enterprise Linux 7 Server RPMs x86_64 7Server" and
  "Red Hat Enterprise Linux 7 Server - Extras RPMs x86_64" (product "Red Hat
  Enterprise Linux Server");
- RHEL 7.9 clients `node1.example.com` (Test) and `node2.example.com` (Prod),
  registered to the Satellite under these names, with outstanding security advisories;
- AAP 2.4 (controller 4.5) with the organization "Default" and these objects:
  execution environment "auto_satellite workshop execution environment"
  (Core 2.15.11, Python 3.9, `redhat.satellite` 3.14.0, `ansible.controller` 4.4.8),
  credentials "Workshop Credential" (machine, SSH to the clients with sudo),
  "Satellite Credential" (Satellite URL and login) and "Controller Credential"
  (login to this AAP).

The demo creates its own lifecycle path, content view and AAP objects next to the
workshop's and only moves the two demo clients; other workshop content and hosts
stay untouched.

## Setup (once per workshop AAP)

In the workshop AAP (organization "Default"):
1. **Project:** name `RHEL sniper patching rhel7`, source control Git, URL
   `https://github.com/kvegh/RHEL-sniperpatching-rhel7.git`, branch `main`,
   execution environment "auto_satellite workshop execution environment". Save; it
   synchronizes.
2. **Job template:** name `RHEL sniper patching rhel7 - Setup`, inventory
   "Workshop Inventory" (any inventory works, the playbook runs on localhost),
   project from step 1, playbook `playbooks/setup.yml`, execution environment
   "auto_satellite workshop execution environment", credential "Controller
   Credential".
3. Launch it. It creates (idempotent, rerun after an update of this repository):
   - the project from step 1 (same name, sync on launch);
   - inventory `RHEL sniper patching rhel7` with `node1.example.com` in group
     `sniper_test` and `node2.example.com` in `sniper_prod`, and the demo
     configuration as inventory variables;
   - the six demo job templates below, label `sniper_rhel7`.

The setup playbook [`playbooks/setup.yml`](playbooks/setup.yml) holds the generic
values (names of the workshop objects, the two clients, the demo's content view and
lifecycle names). It holds no secrets and no workshop addresses: the Satellite URL
comes from the "Satellite Credential" at run time.

## Job templates

All named "RHEL sniper patching rhel7 - ...", one playbook each:

| Job template | Playbook | Credential | Purpose |
|---|---|---|---|
| Setup | `setup.yml` | Controller Credential | Configure this AAP (created by hand, see above) |
| Prepare demo | `demo-prepare.yml` | Satellite Credential | Lifecycle, content view with the live cutoff, version 1.0 in Test and Prod, clients moved |
| Create minor update | `demo-minor-update.yml` | Satellite Credential | Incremental update with the advisories of the requested IDs, promoted to Test |
| Patch host | `demo-patch.yml` | Workshop Credential | Patch the Test or Prod client (requested IDs, or full update), timed |
| Check patch | `demo-check.yml` | Workshop Credential | `yum updateinfo`: fixes installed, none outstanding, no reboot pending |
| Promote to Prod | `demo-promote.yml` | Satellite Credential | Promote the version serving Test to Prod |
| Publish cutoff update | `demo-cutoff-update.yml` | Satellite Credential | Sync, move the erratum cutoff, publish, promote to Test |

Survey inputs: CVE and/or advisory IDs (`sniper_patch_id`, any separators; empty in
"Patch host" means full update, in "Check patch" that no advisory at all may be
outstanding), the lifecycle environment (`test` or `prod`), the cutoff date of the
routine update.

## Demo flow

1. **"Prepare demo"** once. It creates the lifecycle path Library ->
   `sniper-rhel7-Test` -> `sniper-rhel7-Prod`, the content view `sniper-rhel7` on the
   two RHEL 7 repositories with the filters "original packages without errata" and an
   erratum date cutoff, publishes version 1.0, promotes it to both environments and
   moves `node1` into Test and `node2` into Prod. The cutoff is derived live: the day
   before the earliest security advisory still outstanding on the two clients, so
   every outstanding advisory can be patched in the demo. The job lists those
   advisories with their issue dates.
2. **Targeted cycle** with the next outstanding advisory (for example
   RHSA-2023:6823): "Create minor update" with the ID -> "Patch host" Test with the
   ID -> "Check patch" Test with the ID -> "Promote to Prod" -> "Patch host" Prod ->
   "Check patch" Prod.
3. **Patch window:** "Publish cutoff update" with a date halfway between this
   advisory and the next demo advisory -> "Patch host" Test without IDs -> "Check
   patch" Test without IDs -> "Promote to Prod" -> "Patch host" Prod without IDs ->
   "Check patch" Prod without IDs.
4. Repeat 2-3 with the next advisory.

Cycle plan from the advisories outstanding on the workshop clients of the test on
2026-12-07 (baseline cutoff 2023-11-07; the "Prepare demo" output lists them for
every workshop; same-day advisories share one patch window):

| Cycle | Advisory (issued) | Component | Patch window cutoff | Tested |
|---|---|---|---|---|
| 1 | RHSA-2023:6823 (2023-11-08) | python3 | 2023-11-10 | passed |
| 2 | RHSA-2023:6885 (2023-11-13) | python | 2023-11-17 | passed |
| 3 | RHSA-2023:7423 (2023-11-21) | kernel | 2023-11-24 | passed |
| 4 | RHSA-2023:7513 (2023-11-27) | linux-firmware | 2023-12-04 | passed |
| 5 | RHSA-2023:7743 (2023-12-12) | curl | 2024-01-02 | |
| 6 | RHSA-2024:0346 (2024-01-23) | kernel | 2024-01-31 | |
| 7 | RHSA-2024:0753 (2024-02-08) | linux-firmware | 2024-02-24 | |
| 8 | RHSA-2024:1249 (2024-03-12) | kernel | 2024-04-02 | |
| 9 | RHSA-2024:2002 + RHSA-2024:2004 (2024-04-23) | grub2, kernel | 2024-05-14 | |
| 10 | RHSA-2024:3588 (2024-06-04) | glibc | 2024-06-05 | |
| 11 | RHSA-2024:3669 (2024-06-06) | less | 2024-06-08 | |
| 12 | RHSA-2024:3741 (2024-06-10) | bind, dhcp | 2024-06-13 | |
| 13 | RHSA-2024:3939 (2024-06-17) | linux-firmware | (no later advisory) | |

The cutoff includes all advisory types (security, bugfix, enhancement) up to that
date. Use RHSA IDs in the targeted cycles: a CVE can map to several advisories (for
example CVE-2023-40217 to RHSA-2023:6823 and RHSA-2023:6885) and would pull a later
cycle's fix forward. A content view reset does not downgrade installed packages: each
audience needs the next still-outstanding advisory (or fresh workshop clients).

## Test

Functional test = the demo itself, run through the job templates in a workshop AAP;
each job fails visibly when its step fails (`Check patch` asserts installed,
nothing outstanding, no reboot pending). Repeat it with the next outstanding advisory.

Run on 2026-12-07 in one workshop instance, code `a335bd2`: Setup (Job 53, 30 s; rerun
changed=0), Prepare demo (Job 55, 6 min 20 s, cutoff 2023-11-07; rerun Job 59 changed=0),
then four cycles in the order of the cycle plan, all jobs successful:

| Cycle | Minor update | Patch Test (task time, download) | Check Test | Promote | Patch Prod | Check Prod | Cutoff update | Full patch Test | Check | Promote | Full patch Prod | Check | Cycle time |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 RHSA-2023:6823 | 60 (3 min 57 s, v1.1) | 61 (69 s, 7.0 MB, reboot) | 62 | 64 | 65 (66 s, 7.0 MB) | 66 | 67 (6 min 27 s, 2023-11-10, v2.0) | 68 (61 s, nothing to update) | 70 | 71 | 72 (59 s) | 73 | 21 min 39 s |
| 2 RHSA-2023:6885 | 74 (4 min 10 s, v2.1) | 76 (71 s, 5.7 MB) | 77 | 79 | 80 (66 s, 5.7 MB) | 81 | 82 (6 min 27 s, 2023-11-17) | 83 (1 min 54 s, 6.8 MB) | 85 | 86 | 87 (1 min 50 s, 6.8 MB) | 88 | 23 min 17 s |
| 3 RHSA-2023:7423 (kernel) | 90 (4 min 9 s, v3.1) | 91 (2 min 9 s, 76 MB, reboot) | 93 | 94 | 95 (2 min 4 s, 76 MB, reboot) | 96 | 98 (6 min 44 s, 2023-11-24) | 99 (68 s, 5.7 MB) | 101 | 102 | 103 (64 s, 5.7 MB) | 104 | 25 min 46 s |
| 4 RHSA-2023:7513 (linux-firmware) | 105 (4 min 9 s, v4.1) | 107 (2 min 12 s, 80 MB, reboot) | 108 | 110 | 111 (2 min 8 s, 80 MB, reboot) | 112 | 113 (6 min 19 s, 2023-12-04) | 115 (62 s, nothing to update) | 117 | 118 | 119 (60 s) | 120 | 24 min 15 s |

Job numbers are the workshop AAP's job IDs. Observations: about one minute of every
yum run is the metadata refresh of the full RHEL 7 repository (the Satellite's
repositories carry `metadata_expire = 1`); the download itself took at most 2 s
per run (yum's "Total" line). "Publish cutoff update" spends most of its 6-7 minutes in
the repository sync and the publish.

## Runtime and collections

The workshop's execution environment "auto_satellite workshop execution environment"
(`quay.io/acme_corp/auto_satellite_ee:latest`): Core 2.15.11, Python 3.9.19,
`redhat.satellite` 3.14.0, `ansible.controller` 4.4.8 (checked from the image on
2026-12-07). No `collections/requirements.yml`: AAP would install a project's
requirements with precedence over the execution environment, and the workshop
execution environment already has the collections. Core 2.15 is needed because
Core 2.17 and later cannot manage the clients' Python 2.7.

## Raw steps and gaps

Steps without a module, each commented in the playbook:
- `yum update-minimal --cve/--advisory`, `yum updateinfo`, `needs-restarting -r`:
  `ansible.builtin.yum` filters by type, not by ID, and reports neither downloads
  nor pending reboots;
- incremental content view update through the Katello API (`uri`): no module in
  `redhat.satellite` 3.14.0.

After an update of this repository the project syncs at the next job launch only
after its 5-minute cache; sync the project by hand to use a change at once.

## Limitations

- Tested in one workshop instance (2026-12-07). Whether host names, credential and
  execution environment names are identical in every workshop instance is to be
  checked on a fresh workshop.
- The demo patches the workshop clients forward; a rerun of a cycle with an already
  installed advisory changes no packages. There are no snapshots or reverts.
- The workshop's Satellite credential turns certificate validation off; the demo
  playbooks validate (the workshop Satellite has a publicly trusted certificate).
- Without host key checking (AAP default), like the workshop's own job templates.

## Related

- [design_decisions_history.md](design_decisions_history.md) - decisions, differences
  to rhel9, test results and commits.
- [kvegh/RHEL-sniperpatching-rhel9](https://github.com/kvegh/RHEL-sniperpatching-rhel9) -
  the local RHEL 9 version this code derives from; its `playbooks/old/` holds the
  earlier rhel7 code (behaviour reference).
