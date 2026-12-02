# servicenow_patching

Creates one ServiceNow Standard Change.

```yaml
- ansible.builtin.include_role:
    name: servicenow_patching
    tasks_from: create_standard_change
```

The entry point validates `meta/argument_specs.yml`, then sends one
`servicenow.itsm.api` POST to
`/api/sn_chg_rest/change/standard/{snow_standard_change_template_id}`.
`snow_change_payload` is the `data` object. An empty object leaves the
template values unchanged.

`snow_confirm_create` must be true. Check mode returns before the POST.
`SN_HOST` must match `snow_instance_url`. The username and password stay
in the module environment. The API task is `no_log: true` and is not
retried.

Success is published only when the response contains a `CHG` number and
a 32-character sys_id. Those values are `snow_standard_change_number`,
`snow_standard_change_sys_id`, `snow_prepare_change_number`, and
`snow_prepare_change_sys_id`.
