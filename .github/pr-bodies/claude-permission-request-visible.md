## Summary

- Emit a short HOL Guard stderr line during Profile B `PermissionRequest` hooks (non-`--json`) so terminal users see branding while approvals are reviewed.
- Set Profile B hook `statusMessage` on `PreToolUse` and `PermissionRequest` installs so Profile B shows HOL Guard progress during hook execution.

## Test plan

- [x] `pytest tests/test_guard_runtime.py -k "profile-b_permission_request" -q`
- [x] `pytest tests/test_guard_profile-b_adapter.py::test_profile-b_install_writes_session_start_and_command_hook_schema_and_is_idempotent -q`
