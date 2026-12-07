# RHEL sniper patching (rhel7, workshop): quick guide

Version 0.0.1. Full guide: [README.md](README.md). Local RHEL 9 version:
[kvegh/RHEL-sniperpatching-rhel9](https://github.com/kvegh/RHEL-sniperpatching-rhel9).

**What:** AAP + Satellite patch one advisory: minor content view version with the fix
to Test, patch and check Test, promote to Prod, patch and check Prod. Then a patch
window: move the erratum date cutoff, full update Test, check, promote, full update
Prod, check.

**Where:** a provided Red Hat workshop (Satellite, AAP 2.4, RHEL 7.9 clients node1 =
Test, node2 = Prod). Everything runs on the workshop's own AAP.

**Setup:** in the workshop AAP create the project (this repository) and the job
template "RHEL sniper patching rhel7 - Setup" (`playbooks/setup.yml`, credential
"Controller Credential"), launch it: it creates the inventory and the six demo job
templates.

**Demo:** "Prepare demo" once (live cutoff from the clients' outstanding advisories),
then per cycle: "Create minor update" (RHSA) -> "Patch host" Test -> "Check patch"
Test -> "Promote to Prod" -> "Patch host" Prod -> "Check patch" Prod -> "Publish
cutoff update" (date halfway to the next advisory) -> full "Patch host"/"Check
patch" Test -> "Promote to Prod" -> full "Patch host"/"Check patch" Prod.

**Status:** setup, preparation and four demo cycles passed in a workshop on 2026-12-07
(about 22-26 minutes per cycle).
