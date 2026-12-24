# VisiCore - ServiceNow Database

## About this Pack

Collects ServiceNow tables from a database, with one Collector for each of the 23 inputs of the Splunk Add-on for
ServiceNow. It works with MariaDB, MySQL, PostgreSQL and SQL Server. The events have the same format as those of the
add-on. If you do not use Splunk, the Pack writes JSON instead.

**Use this Pack only if you have a copy of your ServiceNow tables in a database.** We know of no way to log in to the
database of a ServiceNow cloud instance. For everything else, use the [ServiceNow Pack][rest], which uses the API and
also brings the labels of fields.

**This version is tested with sample tables, not yet with a real copy of ServiceNow.**

## Installation

You need Cribl Stream 4.21.0 or later. Use 4.21.2 if you can: it fixes a bug that made a Destination's persistent queue
send some events twice.

1. In Cribl, open **Processing > Packs** and add the Pack.
2. In the Pack, open **Knowledge > Database Connections** and edit `vct_servicenow`. Choose the type and enter the
   connection string. Use a login that can only read.
3. Open **Knowledge > Variables** and set the first three variables below.
4. Commit and deploy.

A connection outside the Pack does not work, because the Collectors of a Pack see only the connections of that Pack.

| Variable | Value |
| --- | --- |
| `vct_servicenow_db_seconds` | How your database counts seconds. Copy it from the table below |
| `vct_servicenow_db_schema` | The schema with a dot at the end, such as `'servicenow.'`. Empty by default |
| `vct_servicenow_db_url` | `https://{instance}.service-now.com`. It becomes the `endpoint`, `host` and `source` of an event |
| `vct_index_servicenow_db` | The Splunk index. `main` by default |
| `vct_enable_splunk_fields` | `true` for the format of the add-on, `false` for JSON |

| Database | Connection string | `vct_servicenow_db_seconds` |
| --- | --- | --- |
| MariaDB, MySQL | `mysql://user:password@host:3306/database` | `` `TIMESTAMPDIFF(SECOND, '1970-01-01', ?)` `` |
| PostgreSQL | `postgresql://user:password@host:5432/database` | `` `CAST(EXTRACT(EPOCH FROM ?) AS BIGINT)` `` |
| SQL Server | `Server=host,1433;Database=database;User Id=user;Password=password;` | `` `DATEDIFF_BIG(SECOND, '1970-01-01', ?)` `` |

Keep the backticks around the value.

### What the tables must look like

- One table or view for each ServiceNow table, with the names of ServiceNow, such as `incident` and `sys_updated_on`. Most
  replication and export tools make them this way.
- Times in UTC, as ServiceNow stores them, in a date and time type without a time zone.
- An index on the time field. Otherwise every run reads the whole table.

ServiceNow's own database, on a server you run yourself, is different. It keeps `incident`, `problem`, `change_request`
and other tables together in `task`, partly with other column names. Make a view for each of them first.

## Usage

### 1. Pick the tables

1. In the Pack, open **Sources > Collectors > Database** and open a Collector.
2. Do a **Preview** run, then turn on the schedule.

The Collectors are named `vct_in_servicenow_db_` and the table: `incident`, `problem`, `change_request`, `change_task`,
`em_event`, `sysevent`, `syslog_transaction`, `syslog`, `sys_audit`, `sys_audit_delete`, `cmdb`, `cmdb_ci`,
`cmdb_ci_server`, `cmdb_ci_vm`, `cmdb_ci_app_server`, `cmdb_ci_db_instance`, `cmdb_ci_infra_service`, `cmdb_ci_service`,
`cmdb_rel_ci`, `cmn_location`, `sys_user`, `sys_user_group` and `sys_choice`.

`cmdb` contains `cmdb_ci`, and `cmdb_ci` contains the six kinds below it. Pick one level, or you get the same item more
than once.

The `datatype` and `sourcetype` of an event are `snow:` and the table, such as `snow:incident`.

### 2. Change what a Collector asks for

Change the inner `SELECT` of the **SQL query**:

| To | Change |
| --- | --- |
| Read only some records | Add a condition after the time, such as `AND priority = 1` |
| Read only some fields | Replace `t.*` with a list, such as `t.sys_id, t.number, t.sys_updated_on` |
| Drop a field | Add it to `__exclude`, under **Result Settings > Fields**. Separate fields with commas |

### 3. Collect another table

1. Clone a Collector and give it a new ID. Every clone remembers its own last record.
2. In the query, change the table and, in three places, the time field.
3. Under **Result Settings > Fields**, set `__table` and `__time` to the same names. `__time` is the time of the event.

### Where the settings of the add-on are

| Splunk add-on | This Pack |
| --- | --- |
| Interval, 60 seconds | Cron schedule, every 5 minutes |
| Delay, 0 | *Latest*, 5 minutes ago |
| Start date, one week ago | *Earliest*, one week ago |
| Table, time field, filter, included properties | The SQL query |
| Excluded properties | `__exclude` |
| Index | `vct_index_servicenow_db` |
| Checkpoint | **Manage state** in the Collector |
| Account | The Database Connection |

### What a database cannot give you

- **Labels.** The API sends the label of each field, such as `dv_state="In Progress"`. A database has only the value, such
  as `state="2"`, unless your copy has columns for the labels. Dashboards that use `dv_` fields stay empty without them.
- **Every change.** If a record changes twice between two runs, you get only the last version. Use `sys_audit` for every
  single change.

## How it avoids duplicates and gaps

- A Collector remembers the time of the last record. The next run asks only for later ones.
- Every run stops 5 minutes behind the clock, so that late records have time to arrive. If your copy is more than 5
  minutes behind ServiceNow, set *Latest* to more than that. Otherwise records are missed.
- One run at a time. A run that takes longer than 5 minutes is not started again beside itself.
- After an outage, the next run goes back to the last record, but not further than *Earliest*.

**Keep these settings if you clone a Collector:** max concurrent runs `1`, skippable on, resume missed runs off, and
`vct_state` as the tracking column. Do not add an Event Breaker ruleset. It holds the records back.

Cribl runs 8 scheduled jobs at once by default. If you turn on more than 8 Collectors, raise **Concurrent job limit** in
the Group settings.

## Sample events

The sample is made up. It holds one record each of four tables, as the Collectors hand them over. The Pipeline needs the
fields that a Collector adds, so do not use it in a Datagen Source.

## Upgrades

See [Upgrade an Existing Pack][upgrade] in the Cribl docs.

## Release Notes

### Version 0.1.0 - 2026-12-23

- Initial release

## Authors

- VisiCore Tech - <CriblPacks@VisiCoreTech.com>

## Contributing to the Pack

Open an issue or a pull request in this repository.

## License

This Pack uses the following license: [Apache 2.0](LICENSE).

[rest]: https://github.com/vct-cribl/vct-visicore-stream-servicenow-rest-io
[upgrade]: https://docs.cribl.io/stream/packs/#upgrading
