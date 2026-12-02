# servicenow_patching

Creates one ServiceNow Standard Change.

```yaml
- ansible.builtin.include_role:
    name: servicenow_patching
    tasks_from: create_standard_change
```

`tasks_from` must be `create_standard_change`, without `.yml`. That name
selects both the task file and the argument spec. There is no `main` entry
point.

The entry point validates `meta/argument_specs.yml`, then sends one
`servicenow.itsm.api` POST to
`/api/sn_chg_rest/change/standard/{snow_standard_change_template_id}`.
`snow_change_payload` is the `data` object. An empty object leaves the
template values unchanged.

`snow_confirm_create` must be true. Check mode returns before the POST.
`SN_HOST` must match `snow_instance_url`. The username and password stay
in the module environment. The API task is `no_log: true` and is not
retried. A module failure reports only an HTTP status, or `request_failed`
when the status cannot be read, and says a Change may already exist.

Success sets `snow_standard_change_number`, `snow_standard_change_sys_id`,
and `snow_standard_change_result` only when the record has a `CHG` number
and a 32-character sys_id. Callers map those facts onto their own variables.

This role uses the username/password credential. OAuth `client_credentials`
requires `servicenow.itsm` 2.10.0 or later. The repository pin stays
`>=2.6.3`. The client Execution Environment version is not known from this
repository, and this role does not require the OAuth grant.
