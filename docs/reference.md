# Reference

Installation, optional entity rules, and troubleshooting for the Home Assistant Maintenance Workflow. The [README](../README.md) has the overview and the offline quickstart; [Hermes setup and scheduling](HERMES_SETUP.md) has the scheduling commands.

## Installation reference

For the default Hermes profile, run the following from the cloned repository. For another profile, use its skill and script directories.

```bash
python3 -m venv ~/.local/share/home-assistant-maintenance/venv
~/.local/share/home-assistant-maintenance/venv/bin/python -m pip install .
mkdir -p ~/.hermes/skills/home-assistant-maintenance ~/.hermes/scripts
cp skills/home-assistant-maintenance/SKILL.md ~/.hermes/skills/home-assistant-maintenance/SKILL.md
cp scripts/home-assistant-maintenance.py ~/.hermes/scripts/home-assistant-maintenance.py
chmod 700 ~/.hermes/scripts/home-assistant-maintenance.py
```

Start a fresh Hermes session to load the skill. Configure the CLI locally, check permissions, and inspect the first preview.

```bash
~/.local/share/home-assistant-maintenance/venv/bin/ha-maintenance configure
~/.local/share/home-assistant-maintenance/venv/bin/ha-maintenance doctor
~/.local/share/home-assistant-maintenance/venv/bin/ha-maintenance preview
```

For an approved write, run `~/.local/share/home-assistant-maintenance/venv/bin/ha-maintenance send --yes`. For scheduling, create the job paused, verify access in the actual scheduled context, and resume it after approval. [Scheduling commands](HERMES_SETUP.md)

<a id="new-category-configuration-reference"></a>

## Optional entity rules

All three lists default to `[]`. Adding the workflow to an existing battery/update setup leaves these checks opt-in. Durations such as `90m`, `2h`, or `1d` accept the suffixes `s`, `m`, `h`, `d`, and `w`.

| Key | Required | Optional |
| --- | --- | --- |
| `unavailable_entities` | `entity_id` | `name`, `threshold` (default `2h`) |
| `backup_entities` | `entity_id` and at least one of `failure_states` or `max_age` | `name`, `timestamp_attribute`, `timestamp_timezone` |
| `maintenance_indicators` | `entity_id` and exactly one of `problem_states` or `operator` + `threshold` | `name`, `unit`, `value_attribute` |

Use an ISO 8601 backup timestamp with an offset, or specify an IANA timezone for a local timestamp. Failure and problem states match whole values, case-insensitively. Numeric operators are `lt`, `lte`, `gt`, `gte`, `eq`, and `ne`. Nonnumeric values, nonfinite values, and unit mismatches do not trigger numeric rules.

Each entity may appear once within a category. If the same entity matches multiple optional categories, the digest prefers the outage, then the backup finding, then the indicator. Battery and update findings are evaluated independently.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Missing battery or update | A battery must expose a 0–100 number with unit `%` and either the battery device class or `battery` in its entity ID. A binary low-battery flag is insufficient. Updates require an `update.*` entity with state `on`. Check exclusions. |
| Missing outage | Select the entity explicitly and check Recorder coverage of the whole window. A normal state or insufficient evidence suppresses the finding. The current `last_changed` identifies an outage episode. If that field is missing or malformed, an outage that clears and recurs between polls can stay suppressed until a clean poll is seen. |
| Missing backup or indicator | Inspect the actual entity state, attributes, units, and configured rules. Missing, malformed, or timezone-ambiguous timestamps cannot establish an overdue backup. |
| No new reminder | Check `preview` and `doctor`. An unchanged digest is suppressed. For a scheduled-only failure, verify `remindctl` and Reminders permission from the scheduled process. |
| Uncertain delivery | Inspect the configured list. Use `resolve --outcome delivered --yes` or `resolve --outcome not-delivered --yes` only after establishing what happened. Leave an unresolved job paused. `state-reset --yes` backs up the prior state but can permit a duplicate. |
