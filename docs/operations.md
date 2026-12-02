# Operations

## Normal Patch Cycle

Primary operational playbook: `playbooks/windows/full_patch.yml` runs the
complete lifecycle in one AAP Job Template.

```
Precheck
→ eligibility
→ Discovery
→ Pre-Reboot
→ Apply
→ Post-Reboot
→ Postcheck
→ per-host final report / ITSM update
→ final aggregate report
```

1. **Precheck** — Read-only. Validates the host WSUS configuration, inspects health, searches
   updates, and records pending reboot. Inside Full Patch this does not fail the
   job on blocked/failed status; those hosts are marked ineligible.
2. **Eligibility** — `passed` and `warning` continue. `blocked`, `failed`,
   missing, and unknown skip remediation and remain available for reporting.
3. **Discovery** — Search-only update discovery against WSUS. Never installs.
   A failed search or an unknown count stops remediation before any reboot.
4. **Pre-Reboot** — Runs only after discovery confirms one or more applicable
   updates. It then reboots when this phase's inventory reboot mode and every
   reboot control pass. `if_required` (default) reboots only when Windows reports
   pending reboot. `always` reboots when those safety gates pass even if pending
   reboot is false. Zero applicable updates skip this reboot, including `always`,
   and an already pending reboot is left in place and reported.
5. **Apply** — Runs only when discovery confirmed applicable updates. Installs
   only when `operator_authorize_patch_install` is true and
   in-job readiness gates pass. `win_updates` always uses `reboot: false`. The
   install task uses ansible-core `timeout` (`windows_apply_timeout`, default
   7200 seconds) on Linux AAP controllers (ansible-core 2.16 TaskExecutor,
   SIGALRM). There is no automatic Apply retry and no async/poll. If the
   module does not return `installed_update_count`, the report keeps
   `not_available` rather than `0`.
6. **Post-Reboot** — Runs only when this operation installed updates or the
   install requested a reboot. It then uses the same reboot rules as the
   pre-patch phase (`if_required` or `always`), with its own operator flag.
   An installation failure still stops the remaining lifecycle after the
   failure is recorded.
7. **Postcheck** — Read-only validation after apply/reboot.
8. **Per-host final report / ITSM update** — Builds `patch_final_result` from
   preserved phase history and current host facts. `patched` is true only when
   Apply history proves this job installed updates. `already_compliant` requires
   no applicable updates and satisfactory final checks. `degraded` may occur
   when no updates were installed if follow-up remains, including
   `PENDING_REBOOT`. This step does not update ServiceNow.
9. **Final aggregate report** — One Limit-wide JSON/CSV/Markdown and AAP
   `set_stats` artifact after every host in the Limit has finished Play 1.
   CSV is the concise operational report and includes Reason Code, Pending
   Reboot, and Manual Follow-up Required. JSON is the richer authoritative
   artifact. Optional ServiceNow work notes, report attachment, and follow-up
   incidents run once after those files exist, then optional SMTP. If any
   host result is `failed`, including `UNREACHABLE`, or an enabled ServiceNow
   operation fails, the AAP job fails after those reports. See
   [patch-reporting.md](patch-reporting.md).

Standalone troubleshooting/readiness: `playbooks/windows/precheck.yml`. That
playbook is fail-closed and never remediates.

WSUS client configuration is owned by the client's provisioning/post-provisioning
process. The Windows patching repository validates the effective WSUS
configuration before patch discovery or remediation but does not assign or
configure WSUS servers.

## Variable Ownership

This repository owns the AAP Project and Job Templates in `controller_cac/`.
Inventories and credentials remain external references.

| Layer | Owns |
| --- | --- |
| Git | Playbooks, roles, safety policy, approved target list, application CaC |
| Inventory | Hosts, groups, reboot policy, exceptions, optional `patch_location`, CMDB `sys_id` / `patch_environment`, WinRM |
| Limit | Patch wave / launch population (`patch_wave_name`) |
| Survey | Per-run authorization, maintenance window, change display number |
| Job Template extra-vars / RBAC | `snow_require_change_validation`, `snow_enabled`, `snow_shared_role`, `snow_patching_update_cr_enabled`, `snow_patching_attach_reports_enabled`, `snow_patching_create_incidents_enabled`, `snow_patching_create_ctasks_enabled`, `snow_ctask_assignment_group`, `snow_change_window_gate_enabled`, `snow_change_window_end`, `snow_change_window_safety_margin_minutes`, `snow_change_close_enabled`, `snow_prepare_standard_change`, `snow_standard_change_template_id`, `snow_incident_caller`, `snow_incident_assignment_group`, `snow_incident_priority`, `patch_require_maintenance_window` |
| Credential | Windows and external-service secrets |

## Targeting

All Windows patch jobs require an explicit AAP Limit. Blank Limit, `all`, and
`*` fail.

`windows_hosts` is only the playbook `hosts:` boundary.

Full Patch also requires the Limit to be in `approved_patch_targets`
(`windows_wave_1` … `windows_wave_20`, exact names).
`windows_hosts` is not an approved wave. Standalone Precheck does not enforce
that approved-target list. `patch_wave_name` is set from that Limit.

Change Request preparation uses that same Limit field.
`playbooks/servicenow/prepare_patch_change.yml` targets `windows_hosts` with
`connection: local` and reads `ansible_limit`. It does not read
`patch_wave_name`. The hosts selected for the play must be the complete
membership of `windows_wave_1` through `windows_wave_20`. Preview stays the
default and does not call ServiceNow. Operator inputs are the AAP Limit,
preview or execute, and an existing change number only when resuming.
The approved template supplies fields that `snow_change_payload` does not
set. The default payload is an empty object, and that object is the POST
data. Resume with an existing change number does not open a second change.

Standard Change creation is the preparation job's only create path
(`snow_prepare_standard_change: true`). It is not a survey field. The job
POSTs once to
`/api/sn_chg_rest/change/standard/{snow_standard_change_template_id}`
and sends `snow_change_payload` as `data`. It then links every selected
inventory `sys_id` through the existing `add_cis` operation, passing the
known change number and sys_id. A successful job result is published only
after every affected CI is confirmed. It does not open a Normal Change. Setting
`snow_prepare_standard_change` false fails before any ServiceNow call.
`change_ticket_id` on Full Patch, and
`snow_prepare_existing_change_number` on preparation, still refer to a
change that already exists and do not create another one. An empty
template id, a `snow_confirm_create` value that is not true, check mode,
or an instance URL that does not match the nonproduction URL fails before
the POST. A failed POST reports an HTTP status, or `request_failed` when
the status cannot be read, and says a Change may already exist. It is not
retried. The playbook does not default the required instance URL or
template id; empty strings would satisfy the role's required arguments.
OAuth `client_credentials` requires `servicenow.itsm` 2.10.0 or later.
The declared collection pin remains `>=2.6.3` because this path uses the
username/password credential and the client runtime version is not known.

The ServiceNow team still needs to provide:

- The approved template identifier
- The change state and approval result immediately after instantiation
- Confirmation that a Standard Change accepts the same `task_ci` associations as the current `add_cis` operation

An approved Limit that intersects **zero** hosts never runs play tasks
(including fail-closed asserts). Empty waves must be rejected by inventory or
Controller acceptance, not by assertions inside Full Patch. See
[controller_cac/README.md](../controller_cac/README.md).

## WSUS Validation

WSUS client configuration is owned by the client's provisioning/post-provisioning
process. This repository only reads the host registry and validates it.

A host is `valid` when:

- `WUServer` exists and is non-empty
- `WUStatusServer` exists and is non-empty
- `UseWUServer` is `1`
- both values are structurally valid `http://` or `https://` URLs
- `WUServer` and `WUStatusServer` match (case-insensitive)

| Validation status | Result |
| --- | --- |
| `valid` | Provider `wsus`; `windows_wsus_configured` is true |
| `missing` | Required registry values absent; `windows_wsus_configured` is false; provider `unknown` |
| `invalid` | Values present but not a usable WSUS client config; `windows_wsus_configured` is true; provider `unknown` |

Operators do not choose a WSUS server in a survey. Leftover inventory
`windows_wsus_*` groups or URL group_vars are unused and do not affect
provider or gates.

Standalone Precheck fails when validation is not `valid`. Remediating Apply
fails closed unless the host already has a valid WSUS configuration. This
repository does not write WSUS registry values.

## Patch Authorization

`operator_authorize_patch_install` controls whether Apply can remediate.

When false, Apply stays non-installing. When true, Apply still fails unless
WSUS validation is `valid`, approved Limit, supported OS policy, no pending
reboot, and — when `patch_require_maintenance_window` is true — an open
acknowledged maintenance window also pass. Install authorization does not
authorize reboot.

## Reboots

A reboot runs only when patch installation is authorized, discovery confirmed at
least one applicable update, and all of the following are true:

- The operator authorized that phase (`operator_allow_pre_patch_reboot` or
  `operator_allow_post_patch_reboot`)
- This phase's inventory reboot mode is `always`, or Windows reports a pending
  reboot (`if_required`, default)
- Inventory `patching_reboot_allowed` is true
- The host is not under a patch-cycle exception
- When `patch_require_maintenance_window` is true, the maintenance window is
  acknowledged and currently open

`windows_pre_patch_reboot_mode` and `windows_post_patch_reboot_mode` are
inventory policy (`if_required` or `always`). They are not survey controls.

Inventory policy wins over survey authorization. A survey cannot normally
override `patching_reboot_allowed: false`.

If reboot is required but inventory denies it, the reboot phase skips the reboot,
sets `manual_followup_required`, and does not fail solely for that reason.

## Patch and reboot exemptions

Permanent exemptions live in the Git inventory repository. Set per host or group:

- `patching_exception_enabled` / `patching_exception_reference` — permanent patch exemption
- `patching_reboot_exception_enabled` / `patching_reboot_exception_reference` — permanent reboot exemption

Temporary exemptions are AAP group membership, managed by separate Ops
playbooks. Full Patch only consumes them:

- `windows_patch_exempt_temp` with `patch_temp_reference` and `patch_temp_expires_at`
- `windows_reboot_exempt_temp` with `reboot_temp_reference` and `reboot_temp_expires_at`

Timestamps must be real UTC calendar datetimes (`YYYY-MM-DDTHH:MM:SSZ`).
Matching the ISO-8601 Z shape is not enough; impossible dates such as
February 30, 24:00, or February 29 on a non-leap year fail closed before
remediation. A correctly expired membership no longer grants exemption; the
job reports stale membership and does not modify AAP groups.

`patching_exception_active` is the resolved result (permanent or active
temporary, patch or reboot). Permanent Git flags and references are never
disabled or overwritten by temporary AAP metadata.
`patching_exception_source` is `inventory` when any Git exemption applies,
otherwise `aap_group` for a temporary-only exemption.

An active patch exemption skips patch installation and both reboot phases.
An active reboot exemption skips both reboot phases and blocks patch
installation so the cycle cannot complete halfway. `patching_reboot_allowed`
remains an independent inventory permission and is not an exemption.

Exempt hosts are still inspected and reported (`patched: false`,
`exempt: true`, `result: exempt`).

## Maintenance Window

`patch_require_maintenance_window` (default `true`) is an administrative Job
Template or scheduled-execution extra variable. Do not put it on the operator
survey. Recurring AAP schedules can own execution timing; set the flag
`false` on those templates so operators do not maintain UTC start/end for
each run.

When `patch_require_maintenance_window` is `true`, Apply (when installing) and
actual reboot operations require:

- `maintenance_window_start` / `maintenance_window_end` — UTC ISO-8601
  `YYYY-MM-DDTHH:MM:SSZ`
- `maintenance_window_acknowledged` — must be true
- Current UTC must fall inside the window

When `patch_require_maintenance_window` is `false`, start, end, and
acknowledgement are not required. Authorized install and reboot still use
Limit, install/reboot authorization, host reboot policy, exemptions, and
WSUS checks. Precheck always reports window status and does not enforce it.

Fit an open window by shrinking the Limit or increasing approved concurrency
(`patch_serial` / `forks`). Reducing `patch_serial` (default `1`) **increases**
wall-clock time because Play 1 processes fewer hosts at once. See
[aap-controller-setup.md](aap-controller-setup.md).

## Failure Behavior

| Condition | Result |
| --- | --- |
| Missing, blank, `all`, or `*` Limit | Job fails |
| Full Patch Limit not in `approved_patch_targets` | Job fails |
| Missing or invalid WSUS client configuration | Standalone Precheck fails. Full Patch marks the host ineligible and continues reporting. Remediating Apply fails. Repair WSUS in provisioning; this repository does not configure it. |
| Pending reboot before remediating Apply | Apply fails closed. It does not reboot. |
| Invalid or closed maintenance window | Remediating Apply and actual reboot operations fail when `patch_require_maintenance_window` is true |
| Invalid `windows_*_patch_reboot_mode` | Reboot phase fails closed |
| `patching_reboot_allowed: false` | Reboot skipped; `manual_followup_required`. Job does not fail solely for this. |
| Unreachable Windows host | Host remains in the Limit and is reported as `failed` / `UNREACHABLE`. Missing probe evidence is `not_available`, not a confirmed healthy or zero value. JSON/CSV/Markdown and optional SMTP still run. The Full Patch job then fails. `degraded`, `exempt`, `blocked`, `already_compliant`, and `unknown` do not fail the job by themselves. |
| Update search failed after retries | Search does not coerce a zero count. Remaining updates are `not_available` (not `already_compliant`). Discovery records evidence, then fails closed so Apply is skipped. Precheck marks the host ineligible. Final reporting still runs. |
| Apply install failed or hit `windows_apply_timeout` (default 7200s) | Installation evidence is recorded (`updates_installed` stays `not_available` when the count is unknown, never coerced to `0`). The host then fails closed. No automatic Apply retry or async/poll. JSON/CSV/Markdown still run; the AAP job fails afterward. |
| Temporary exception | Host reported as `exempt`; `patched: false`; install and reboot skipped. Does not fail the job solely because it is exempt. |
| Client PowerShell precheck failed (when enabled) | Standalone Precheck fails. Full Patch marks the host ineligible. Remediating Apply fails. |
| Unsupported OS policy | Remediating Apply fails |
| Production CR validation required but shared ServiceNow role absent, failed, or unknown | Eligible host skips remaining remediation. Final JSON/CSV/Markdown still run. The Full Patch job then fails. Lab templates with `snow_require_change_validation=false` do not require ServiceNow. |

## PowerShell Client Precheck

Disabled by default (`windows_powershell_precheck_enabled: false`).

`client_precheck.ps1` is the integration point. Replace it with the approved
client script before enabling.

When enabled, malformed output, execution failure, `critical_failed=true`, or
`overall_health=failed` blocks remediation. Minimum required fields:

- `critical_failed`
- `overall_health`

## ServiceNow

See [external-contracts.md](external-contracts.md).

Pre-remediation validation still uses `roles/servicenow_change`. It does not
call ServiceNow itself. `snow_require_change_validation`, `snow_enabled`, and
`snow_shared_role` stay administrator Job Template extra-vars, not survey
fields. Do not point `snow_shared_role` at `servicenow_patching_change`.

Lab Job Template extra-vars: `snow_require_change_validation=false` so
authorized testing can run without the unpublished shared role. Production
must set it `true` with `snow_shared_role` empty until that role is in the
EE; remediating hosts then fail closed. Eligible hosts validate **per host**
(CI scope) before pre-reboot. Failures skip that host's remaining
remediation, keep final reporting, then fail the job.

After Play 2 writes the JSON, CSV, and Markdown reports, Full Patch can
update the existing change and attach those files through
`roles/servicenow_patching_change`. Both operations are off unless an
administrator sets the extra-var:

| Variable | Default | Meaning |
| --- | --- | --- |
| `snow_patching_update_cr_enabled` | `false` | One work note on the existing `change_ticket_id`. Does not approve, change state, or close the change. |
| `snow_patching_attach_reports_enabled` | `false` | Attach the report files already written in this job. |

These are not survey fields. Leave both `false` until the Windows Full Patch
Job Template has the existing ServiceNow credential (`SN_HOST`,
`SN_USERNAME`, `SN_PASSWORD`) and an Execution Environment that contains
`servicenow.itsm` and can reach that instance. The calls run once per job
from the aggregation play, not once per Windows server. A failure is recorded
separately from patch results, leaves the report files in place, still allows
optional SMTP, and fails the job.

The report field `snow_ci_sys_id` is copied from the inventory variable
`sys_id`. That is the CMDB configuration item sys_id already synchronized
onto each Windows host. This repository does not look up another CI id and
does not modify CMDB. A missing `sys_id` leaves `snow_ci_sys_id` empty. An
invalid value is still written on the patch report so the mapping problem is
visible. Neither case changes the host's patch result.

Follow-up incidents use `roles/servicenow_incident` and stay off unless an
administrator sets `snow_patching_create_incidents_enabled: true`. The same
credential and Execution Environment are required. When at least one host
needs follow-up, set `snow_incident_caller`. `snow_incident_assignment_group`
and `snow_incident_priority` are optional and are omitted when empty. A job
with no follow-up hosts does not fail because those values are absent. Do not
survey them, and do not put a user, group, or priority in Git.

Candidates are hosts in this job's `patch_workflow_report` whose
`manual_followup_required` is true. Exempt hosts are skipped. A degraded
host is included only when that flag is already true. Each candidate is one
create call. The correlation id is
`aap-patch:<change number>:<hostname>:<reason code>`. It does not include the
AAP job id, so a rerun of the same change, host, and reason reuses the
incident. The role still looks up that id before insert. Two creates at the
same moment can both insert. An incident an operator has already closed is
reused, not reopened; opening another one needs a new correlation id and a
separate policy decision.

A missing or invalid CI sys_id is recorded on `snow_patching_incident_results`
and is not sent to ServiceNow. One failed create does not stop the remaining
hosts, does not change patch results, and does not delete the report files.
Optional SMTP still runs. When creation is enabled, any recorded incident
failure fails the AAP job. Review incidents in ServiceNow by the correlation
id or the incident number in the job's `snow_patching_incident_results`
artifact. `patch_workflow_report` is not rewritten.

Change Tasks for affected VMs are off
(`snow_patching_create_ctasks_enabled: false`). That switch and
`snow_ctask_assignment_group` are administrator extra-vars, not survey
fields. After the JSON, CSV, and Markdown reports are written, an enabled
job selects `patch_workflow_report` hosts whose `result` is `failed` or
`degraded`, excluding `success`, `already_compliant`, `exempt`, and hosts
with `exempt: true`. Failed and degraded hosts are sorted by hostname only
and grouped at most five per request. They are not grouped by status, reason,
environment, location, or application. Each request records the parent
`change_ticket_id`, the assignment group, hostname, status, reason, KB
articles from `updates_failed_kbs` and `updates_installed_kbs` when those
report fields have them, and the AAP job id. The correlation id is
`aap-patch-ctask:<change number>:<AAP job id>:<batch>`. Repeating that
preparation in the same execution does not add a second copy. No Change Task
API call is implemented, and one `cmdb_ci` value is not used for the batch.
A failure leaves the report files in place, still allows optional SMTP, and
fails the AAP job.

Parent Standard Change closure is off (`snow_change_close_enabled: false`).
The intended order is patch, finalize the report, prepare Change Tasks,
attach or reference that report, then close the parent before the approved
window ends. Report files are written before Change Tasks because the tasks
read the report. The existing report attachment stays in its current step.
Closure is the last ServiceNow step and does not call the normal change
close operation. `snow_change_window_end` is the UTC end time from the
validated change. `snow_change_window_safety_margin_minutes` is how many
minutes before that end the remaining completion work must still fit. Both
are administrator settings. `snow_change_window_gate_enabled` defaults to
false. When it is true and the end time is missing, or the clock is inside
the safety margin, remediation does not start. The patch report is not
rewritten by that gate. `snow_parent_change_closed` stays false unless a
future confirmed ServiceNow response says the change is closed. A closure
failure leaves the report in place and fails the AAP job.

The ServiceNow team still needs to provide, before Change Task creation or
parent closure can be activated:

- The Change Task API and its required fields
- The parent-change field that links each task to the Standard Change
- How up to five configuration items are associated (not one `cmdb_ci`)
- The idempotency field that can store `aap-patch-ctask:...`
- The assignment group name or sys_id for `snow_ctask_assignment_group`
- The task state to open, with no automatic closure of the task
- The validated-change field that holds the approved window end
- Whether a Standard Change can be closed while Change Tasks remain open
- The close code, state, and API for that Standard Change closure

Do not enable `snow_patching_create_ctasks_enabled`,
`snow_change_window_gate_enabled`, or `snow_change_close_enabled` until those
answers exist. Offline tests do not create or close ServiceNow records.

Safe test: leave the switch false, or run
`tests/servicenow/test_followup_incidents.yml`. That test does not write to
ServiceNow. A live test needs a non-production change, the credential, and
the rebuilt Execution Environment. Do not point the test flags at production.

## SMTP Reporting

Optional. Disabled by default (`report_email_enabled: false`). When enabled,
Full Patch sends one plain-text summary after the aggregate CSV is written.
It does not change patching results. Files written inside the Execution
Environment are ephemeral; emailing a report does not satisfy enterprise
evidence-retention requirements.

Enable with extra-vars or Controller extra variables. Do not survey SMTP
secrets. Do not store passwords in Git or inventory.

| Variable | Default | Meaning |
| --- | --- | --- |
| `report_email_enabled` | `false` | Send the summary email |
| `report_email_smtp_host` | empty | SMTP relay hostname (required when enabled) |
| `report_email_smtp_port` | `587` | SMTP port |
| `report_email_smtp_secure` | `starttls` | `starttls`, `always` (implicit TLS), or `never` (plaintext) |
| `report_email_smtp_username` | empty | Optional SMTP username |
| `report_email_smtp_password` | empty | Optional SMTP password |
| `report_email_from` | empty | From address (required when enabled) |
| `report_email_to` | `[]` | Recipient list (required when enabled) |
| `report_email_attach_csv` | `true` | Attach the existing CSV report |
| `report_email_fail_on_error` | `false` | If `true`, SMTP failure fails the job after reporting |

Authenticated SMTP requires both username and password. Leave both empty for
an unauthenticated relay. Inject credentials from an AAP Credential (custom
credential type or extra-var/environment injection:
`REPORT_EMAIL_SMTP_USERNAME` / `REPORT_EMAIL_SMTP_PASSWORD`). TLS certificate
validation remains enabled for `starttls` and `always`. Use `never` only for
isolated capture servers such as Mailpit.

The Execution Environment must reach the SMTP host. Rebuild
`windows-patch-ee` after adding `community.general` so `community.general.mail`
is available.

CSV attachment uses `patch_final_report_csv_path` from `final_write.yml`. It
is not regenerated. If the file is missing, email is not sent.

SMTP failure records `report_email_delivery_status=failed`, warns the
operator, and leaves patch results unchanged. The job continues unless
`report_email_fail_on_error=true`.

### Mailpit / homelab

Supply host and port externally. Example extra-vars (placeholder IP only):

```yaml
report_email_enabled: true
report_email_smtp_host: "192.168.4.X"
report_email_smtp_port: 1025
report_email_smtp_secure: never
report_email_from: "aap-test@example.test"
report_email_to:
  - "patch-reports@example.test"
report_email_attach_csv: true
```

### Client SMTP relay

```yaml
report_email_enabled: true
report_email_smtp_host: "smtp.example.client.tld"
report_email_smtp_port: 587
report_email_smtp_secure: starttls
report_email_from: "aap-windows-patch@example.client.tld"
report_email_to:
  - "patch-reports@example.client.tld"
```

Set username/password through AAP Credentials, not in this file.
